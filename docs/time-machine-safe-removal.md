# Safe removal of Time Machine storage

*Disk Watch engineering note, 25 December 2026*

**Which storage would lose access if this cable were pulled?** Disk Watch should answer that question before offering to disconnect a backup drive. A successful request for one volume covers only part of the answer.

## Decision for the first release

Start with a read-only preview of one selected, directly attached external backup device. List affected volumes, visible clients and any gaps in coverage. Keep automatic removal disabled for unqualified layouts. This note proposes a design and tests. No physical drive, cable or backup was tested here.

## A case that breaks a disk-by-disk approach

Consider an image stored on a striped set across drives A and B. Its shadow file, which receives writes, lives on C. The Mac shares the mounted image over SMB. This is a hypothetical test case built from [striped storage](https://support.apple.com/guide/disk-utility/overview-of-creating-disk-sets-dskufd8dce72/mac) and [image shadow files](https://man.freebsd.org/cgi/man.cgi?apropos=0&manpath=macOS+13.6.5&query=hdiutil&sektion=1).

Removing C threatens the mounted image even if no process is writing to the base file on A or B. Removing A can break reads needed by a writer on C. A client on another computer may keep the image busy after local apps close.

**Block this request.** Trace the clients, image, shadow and complete set before acting. A request to detach C grants no authority to eject A or B, close a remote client, or dismantle the array.

## What the operator should see

A local button, Shortcut or Home Assistant request should return the selected drive and the scope of the result. Keep a local status display if the remote link drops. Distinguish “Backup stopped”, “Volume unmounted”, “Device ejected” and “Cable safe to disconnect”. If only the first three are known, say “Cable unverified — keep connected.” A missing device or an expired timer never earns a green light.

## What Disk Watch already does

The public [discovery baseline](https://github.com/Shorewood-Analytics/didactic-goggles/blob/543a3dc51ef8d6de6f744d70fb1a521bb6ae628d/README.md#discovery-policy) at `543a3dc` lists physical media, including built-in SD cards, and excludes synthesized media. [DiskMonitor](https://github.com/Shorewood-Analytics/didactic-goggles/blob/543a3dc51ef8d6de6f744d70fb1a521bb6ae628d/Sources/DiskDiscovery/DiskMonitor.swift) retains its last snapshot after a refresh error. Keep that inventory useful for display, but require fresh evidence for an action.

### Existing work to reuse

The separate `codex/full-disk-window` revision `629c065` contains a broader Eject All workflow. Its [ejector](https://github.com/Shorewood-Analytics/didactic-goggles/blob/629c06570342e7e8b35809d2f351720a924a0985/Sources/DiskDiscovery/DiskEjector.swift#L67-L129) checks attachment identity, rejects ambiguous layouts and detected system mounts, and unmounts deeper whole media before the physical drive. It uses non-force Disk Arbitration requests. The [coordinator](https://github.com/Shorewood-Analytics/didactic-goggles/blob/629c06570342e7e8b35809d2f351720a924a0985/Sources/DiskDiscovery/EjectionCoordinator.swift#L85-L161) handles busy responses and [checks disappearance](https://github.com/Shorewood-Analytics/didactic-goggles/blob/629c06570342e7e8b35809d2f351720a924a0985/Sources/DiskControl/MacEjectionService.swift#L19-L26) after success. Preserve those checks.

### Where the targeted action needs more evidence

**An empty result can look successful.** The [headless command](https://github.com/Shorewood-Analytics/didactic-goggles/blob/629c06570342e7e8b35809d2f351720a924a0985/Sources/DiskControl/HeadlessEjection.swift#L22-L38) calls `allSatisfy` on its results. An empty array passes by definition. A targeted shortcut must require exactly one matching physical target, its complete dependency list and an outcome for every required step. Never convert exit code zero alone into permission to unplug.

**Inventory gaps matter.** [MediaLayout](https://github.com/Shorewood-Analytics/didactic-goggles/blob/629c06570342e7e8b35809d2f351720a924a0985/Sources/DiskDiscovery/MediaLayout.swift#L60-L114) flags a second parent as ambiguous and follows one parent. Failed parent enumeration can end that walk. Its capacity snapshot filters out sources outside `/dev/`. Keep that filter for capacity reporting. Use a separate inventory for network mounts, exports, images and all backing stores. A failed scan means unknown.

**Busy has several causes.** The [process inspector](https://github.com/Shorewood-Analytics/didactic-goggles/blob/629c06570342e7e8b35809d2f351720a924a0985/Sources/DiskControl/BlockerInspector.swift#L27-L58) reports visible holders and limitations. An open handle can block removal without being a writer. A missing PID cannot rule out kernel activity, a remote client or a guest OS.

The branch contains [APFS and exFAT image tests](https://github.com/Shorewood-Analytics/didactic-goggles/blob/629c06570342e7e8b35809d2f351720a924a0985/Tests/DiskDiscoveryTests/EjectionIntegrationTests.swift). Those tests exercise software paths. Physical unplugging, cable identity and multi-device recovery still need qualification.

## Resolve the destination at run time

### Begin with the backup role

Query [configured destinations](https://keith.github.io/xcode-man-pages/tmutil.8.html#destinationinfo) on each request. A direct launch of `tmutil destinationinfo -X` can provide structured data without a shell. It still requires executable access and a verified parser on the target macOS version. If unavailable, report that discovery failed.

Keep destination ID, volume UUID, mount path, BSD device name and live registry ID separate. Select the intended local destination by policy. Require a unique, currently mounted match. An offline destination, a network URL or a [local snapshot](https://support.apple.com/en-euro/guide/mac-help/mh35860/27/mac/27) on the startup disk cannot identify a removable drive. If a drive is replaced, re-resolve the role and verify eligibility afresh.

### Trace through APFS in both directions

Map the [mounted path](https://developer.apple.com/documentation/diskarbitration/dadiskcreatefromvolumepath%28_:_:_:%29) to a Disk Arbitration object. An APFS container can have a synthesized whole disk. Apple’s [whole-media definition](https://developer.apple.com/documentation/kernel/kiomediawholekey) includes virtual disks, and its [lookup code](https://github.com/apple-oss-distributions/DiskArbitration/blob/a542bda934211dc3c301bfdcc7f21349c4164a85/DiskArbitration/DADisk.c#L286-L330) returns the first whole medium it reaches.

Apple’s [physical-store example](https://github.com/apple-oss-distributions/bless/blob/87117e9ad2d7d44f7e3e004e1fe7e553cf9be1ae/libbless/APFS/BLAPFSUtilities.c#L194-L244) iterates multiple parents. Enumerate [all relevant parents](https://developer.apple.com/documentation/iokit/1514366-ioregistryentrygetparentiterator), identify physical media and then find the other consumers of each. Avoid fixed ancestor counts. A [second APFS volume](https://support.apple.com/en-gb/guide/mac-help/mh15139/mac) can share the backup drive, and another partition can hold a different filesystem.

### Identify what would disconnect

Check [interconnect location and protocol](https://github.com/apple-oss-distributions/DiskArbitration/blob/a542bda934211dc3c301bfdcc7f21349c4164a85/diskarbitrationd/DADisk.c#L583-L621), protect startup and internal storage, and bind the live [media object](https://developer.apple.com/documentation/diskarbitration/dadiskcreatefromiomedia%28_:_:_:%29) to the request. Invalidate the plan on changes, sleep or failed refresh. A [registry entry ID](https://developer.apple.com/documentation/iokit/1514719-ioregistryentrygetregistryentryi) cannot establish long-term identity.

Map the selected port, dock and dependent devices separately. A USB-C connector can carry storage and the network path used to control it. If the mapping is incomplete, withhold cable clearance. A new background process is optional. An on-demand scan can [arm notifications](https://developer.apple.com/documentation/iokit/1514362-ioserviceaddmatchingnotification) before the first snapshot and watch through completion.

## Find every affected client

Record each dependency as **consumer depends on provider**. Starting at the proposed disconnect, walk back to all consumers. For each consumer, inspect its other providers for consistency. This expands the evidence required without expanding permission to remove devices.

### Storage sets and foreign media

Distinguish striped sets, concatenated JBOD and independent drives in one enclosure. Identify partitions, members, logical sets and every backing device. A hidden controller layout, missing member or unexplained hybrid partition map blocks automatic action. For Linux or Windows media, preserve unknown partitions in the inventory. Look for raw-device and VM ownership even without a mounted filesystem. Never mount, repair or initialize a disk just to identify it.

### Disk images and network shares

Record mounted image devices, backing files, segments or bundle directories, and a separate shadow when present. Resolve each to its own backing mount. [Apple Developer Technical Support](https://developer.apple.com/forums/thread/721232) recommended `hdiutil info -plist` in 2022. Treat denied, truncated or incomplete results as unresolved.

A [local mount flag](https://developer.apple.com/library/archive/qa/nw09/_index.html) describes one mount. A [network backup](https://eclecticlight.co/2021/04/16/time-machine-to-apfs-using-a-network-share/) can present an APFS image backed by a sparse bundle on a server. Also check the reverse direction, where this Mac exports local files to remote writers. A network interruption cannot certify that a server finished writing.

### Inspect without fetching content

Avoid opening files or recursively scanning the backup tree. [Apple TN3150](https://developer.apple.com/documentation/technotes/tn3150-getting-ready-for-data-less-files) warns that even metadata checks can materialize dataless ancestors. On a dedicated synchronous thread, save the prior I/O policy, disable dataless materialization with `setiopolicy_np`, and restore the policy on every exit. If protection fails, skip the probe. Treat `EDEADLK` as incomplete evidence.

A placeholder, an offline volume and a genuinely empty filesystem are different states. A placeholder alone cannot establish sync status. The policy provides no general protection against network I/O.

## Release storage in dependency order

### Establish a consistent plan

Freeze the request ID, attachment generation, requested scope and expected participants. Assign each dependency a source, observation time and status. Block on incomplete coverage, cycles, unexpected siblings or protected devices. Recheck before each action. Coalesce repeat triggers for the same pending request. A new attachment needs a new decision.

### Stop writers before removing providers

Obtain confirmation that the relevant backup has stopped. Apple’s [backup controls](https://support.apple.com/en-ie/guide/mac-help/mh19531/27/mac/27) address the running job separately from ejection. The documented `tmutil stopbackup` takes no destination argument. Do not cancel a different job based on a guess.

Coordinate all affected clients. Prevent new writes where supported, ask owners to save and close, then confirm release. Do not kill processes, quit unrelated apps or force unmount. If a client, export or array cannot be safely coordinated, stop. For supported layouts, release clients before image mounts, detach images before backing volumes and unmount volumes before ejecting hardware.

### Check each result

Require [non-force unmount completion](https://developer.apple.com/library/archive/documentation/DriversKernelHardware/Conceptual/DiskArbitrationProgGuide/ManipulatingDisks/ManipulatingDisks.html) for every mounted target. Distinguish an already-unmounted target with independent evidence from an unverified refusal. Recheck the same device, require a successful eject callback and verify the expected removal without intervening topology changes. Disappearance before confirmation is inconclusive.

In [Disk Arbitration 535.0.10](https://github.com/apple-oss-distributions/DiskArbitration/blob/a542bda934211dc3c301bfdcc7f21349c4164a85/diskarbitrationd/DARequest.c#L379-L500), an `ENOTTY` response to `DKIOCEJECT` becomes status zero on one path. A callback alone cannot certify physical removal. This source observation needs hardware validation on each supported OS and enclosure.

**At ten seconds**, show the current result locally. If unresolved, say “Still pending — keep connected.” **In the 30-minute preparation mode**, allow time to close work and resolve blockers. Neither deadline cancels an outstanding request or authorizes unplugging.

## Qualification plan

Begin with synthetic dependency graphs and recorded, redacted event sequences. The cases below are proposed tests. None is a reported hardware pass.

| Test case | Required outcome |
| --- | --- |
| No match or two namesakes | No action and no success from an empty result. |
| A returns late after B reuses its name | Ignore A’s callback for B. B receives zero requests. |
| Two writers and a busy sibling | Closing one writer is insufficient. No forced release. |
| RAID 0, JBOD or split image | Find every member and shadow. Block partial removal. |
| Remote share or lost control link | Keep the local result authoritative. Silence proves nothing. |
| Raw VM disk or unknown partition | Retain the dependency even with no mount point. |
| Dataless ancestor | No content download. Block when a required lookup fails. |
| Timeout, repeat or early removal | No duplicate eject and no clearance from disappearance. |
| Qualified idle drive | Verify all callbacks, identity and final state. Limit clearance to the proven scope. |

### Evidence for release

Use a disposable non-backup drive first, then a disposable Time Machine destination. Use isolated fixtures for arrays, shares and guests. Test the direct and sandboxed builds separately. Test local control before a Shortcut or Home Assistant trigger over SSH. Include a network loss during the request.

Record OS build, connection type, request and attachment IDs, affected resources, callback order, timestamps, refusals and final state. Keep raw paths, serials, account names and network details out of public fixtures. Require an independent check that unrelated media received zero actions.

**First implementation milestone.** A read-only report that explains which resources would lose access and why a request would be blocked. Enable a removal path only for topologies that pass the corresponding tests.
