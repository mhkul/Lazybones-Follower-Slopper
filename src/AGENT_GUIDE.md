# Lazybones Follower Slopper 0.1.12: agent guide

The Windows x64 application builds a follower ZIP from a selected Skyrim save
and matching finished RaceMenu export. Operate its WinForms GUI. There is no
supported unattended follower-build API. Internal evidence switches, startup
observers and historical runners are diagnostics, not public automation
interfaces. An agent without suitable GUI control should explain that limit
and let the user operate the app; launch success does not prove build completion.

## Install and select the environment

Extract to a user-owned application folder outside Skyrim, mod and input
trees. Keep the EXE, README, guide and `src/` together. End users install no
Python or .NET: both runtimes are bundled with automatic private extraction.
The application is unsigned.

For MO2, register `Lazybones Follower Slopper.exe` as an ordinary executable,
leave Arguments empty, and Run through the intended existing profile. An
open MO2 alone does not select its merged Data environment. Direct launch
uses physical/deployed Data and effective INIs/plugin order; choose the Skyrim
folder if discovery needs help. Check the environment displayed by the app.
Startup, input and build checks validate selected source identity/winners.
Save discovery uses the effective save location; RaceMenu discovery uses
`Data/SKSE/Plugins/CharGen` in the selected environment, rather than assuming
Overwrite. Choose files explicitly when needed. Do not change profiles,
activate/install mods or launch Skyrim to continue without user authorization.

User manual testing passed on the current Skyrim SE 1.5.97/MO2 setup.
Accepted appearance/SMP behavior remains the baseline.
Other game/store/manager combinations, AE, VR and actual Vortex
setups are unverified. Versions are informational; required source/format
checks still apply and do not establish universal compatibility.

## Operate the GUI

1. Choose the save and finished RaceMenu head NIF. Continue resolves/checks
   the co-save, tint DDS and JSlot. Use companion recovery when requested;
   `Change RaceMenu preset…` replaces an incorrect automatic JSlot match.
   A shared filename does not prove association. Obtain the user's decision
   for unresolved character/export choices; never rename inputs or guess
   matches to bypass validation. `Cancel checking` stops preparation.
2. Review Basic/Advanced settings: identity, voice, stats/level behavior,
   curated spell/perk packages and optional marriage. Marriage starts unchecked;
   blank Maximum imposes no user cap. Hover or F1 provides help. Advanced Race
   defaults to a new private custom race. Existing captured race retains its
   provider's behavior/dependency and packages no actor race skeleton. Required skin/equipment/SMP models remain included even when their filenames contain skeleton. Respect the shown
   dependency/compatibility consequences.
3. Advanced Equipment / `Choose items…` includes mesh-bearing armor, weapons and ammunition by default.
   Omissions apply to every chosen output, preserve shared inputs and persist
   for the current save/environment; changing character/setup resets them.
   Review individual `Package standalone` / `Retain dependency` asset choices.
   Retained assets require their actual providers. Standalone selection does
   not prove complete closure when unresolved-reference warnings remain.
   Missing compatible prebuilt outfit projects retain the captured meshes
   automatically, with warnings that preset baking is unavailable for those
   meshes. Restore compatible projects when a baked result is required. Review
   Build details and the generated install instructions; captured meshes may
   not match the requested shape. Equipment omissions and output selections
   remain your choices.
   When generated keyword assignments still require a mod after standalone
   packaging, or their provider is unavailable, review Keep or remove
   keywords. Keep keywords and build is the default; unavailable links remain
   unresolved with warnings. Check individual generated-record assignments
   and choose Remove selected keywords to remove those keywords, or cancel. Removal can change gameplay or
   compatibility. Shared assignments, original mods and independently required
   masters stay intact. The choice applies to all selected outputs; unchanged
   choices are reused on retry, while changed source evidence requires review.
4. Select applicable BodySlide build, OBody NG (as-is), or both; acknowledge
   asset-sharing responsibility before Build. One output makes a plain ZIP;
   both build versions for a FOMOD installer choice.
   Non-OBody capture uses as-is meshes and manufactures no OBody route.
   BodySlide build (Prebuilt) uses authored XML and compatible projects only for
   actual OBody-preset-affected meshes. Unaffected meshes/base hands/feet stay
   as-is. OBody NG (as-is) uses captured winning installed meshes with compatible morph
   files and private reference edits. If the preset source or compatible
   project is ambiguous, obtain the user's choice instead of inventing it.
5. `Save ZIP to` / Change chooses delivery (default: Documents / Lazybones
   Follower Slopper / ZIPs). Only the finished ZIP is delivered there; earlier
   ZIPs remain. Build revalidates the environment. Use `Cancel build` and wait.
   Read precise input/operation errors and correct the identified problem.
   If optional-item omission is offered, obtain the user's choice instead of
   silently excluding requested content or inventing data.
6. Completion shows the actual ZIP path and warnings. `Show ZIP in folder`
   selects it in Explorer; `Edit follower settings`, `Choose another character`
   and `Exit` support the next action. `Retry saving ZIP…` recovers failed
   delivery without rebuilding. Confirm the ZIP exists before reporting success.
   Read `Build details` for named warnings and local receipts.

`Error report…` for equipment/build failures removes identifying details by
default. The dialog and `Copy report` use the same payload: report-local BSA,
plugin, asset and content aliases, known error categories/call sites, versions,
counts, offsets, byte lengths and available child stage/exit evidence. Unknown
prose and input fingerprints are withheld; no reverse mapping or upload is
included. Review before sharing: numeric facts can still characterize a setup.
`Save diagnostic ZIP…` saves only the safe report and a fixed manifest by
default. `Include private files (not anonymized)` is explicitly unchecked;
when selected, it adds a stable snapshot of allowlisted logs, plans, child
identity/exit/progress, generated plugin/records and compact record overlays
from that attempt. Private bundles carry a notice and a private filename;
paths, character/mod names and settings may be exposed. Share privately.
There is no second consent gate and no automatic upload. Missing/empty,
unreadable and omitted evidence are recorded accurately; JSON is never
silently truncated. Logs keep at most a 256 KiB tail; other files at most
4 MiB; the private collection is at most 256 files and 32 MiB of payload.
Saves, RaceMenu exports, full masters/mods, geometry, textures and executables
are excluded. A preflight/equipment export may contain only its safe report.
Actionable local errors still name the selected inputs. Build details, result
JSON and owned work/log files are operational data and may contain private
identifiers; do not describe or share those as anonymized reports. Bounded child
evidence comes only from known files in the current owned attempt; missing/empty
logs and recognized crash exits are reported without inventing an underlying
cause. A BodySlide tool log may include earlier stages. Earlier releases and
reports already copied are not retroactively protected.

`Recent diagnostics…` on the landing page reprojects recent raw result data
through the safe report factory; it never trusts saved prose as anonymous.
It also offers `Save finished ZIP…` when delivery is pending, including after
restart. Revalidation protects original source directories and checks the
finished package hash before copying; unavailable old configuration leaves
the pending package intact. Ordinary Retry saving ZIP remains available.

New build folders carry versioned ownership and file leases. After confirmed
stopped children, a compact private snapshot is captured before bulky asset,
tool, intermediate and redundant internal ZIP copies are removed. Failed and
cancelled attempts keep compact evidence; a failed/cancelled ZIP save keeps
the full finished attempt and request for recovery. Successful Save releases
it. Cleanup errors are best effort and cannot replace the build result.
Startup/post-build maintenance keeps at most eight compact attempts, seven
days and 128 MiB. Active attempts, exports and pending delivery are exempt.
Pending packages are intentionally retained until successful delivery.
Completion is recorded at the package producer before result publication;
confirmed delivery has a separate ownership-bound, readback-verified receipt.
An exited owner or absent pending flag never proves delivery. ZIPs/ambiguous
completion evidence retain the complete attempt and request even before the
top-level result exists. Recovery requires final structural success and
matching owned package evidence; stage-only or incomplete receipts are kept
without claiming a completed follower. An unavailable/changed external saved
copy or inconsistent delivery receipt also prevents package removal.

Only positively marked direct children of the configured work root are
eligible. PID plus creation time, pre-launch intent and current child records
prove inactivity; missing identity after a crash means retention, not guessed
shutdown. Links/traversal, unknown legacy folders and user-selected parent
directories are not swept. New runtimes have lifetime reader leases, tracked
launches and inherited Python/native child leases. Stale inactive runtime
payloads may be reclaimed after seven days or beyond two inactive caches /
512 MiB; current and leased caches are exempt. Orphaned partial extraction
is eligible after one day. Unknown extra files prevent runtime sweeping. Legacy caches and
the CLR's separate .NET bootstrap extraction lack this lifecycle proof and
remain untouched. This is not an instruction to purge arbitrary AppData.

Recoverable missing textures, sounds and other references generally retain
requested items/proved assets with original safe unresolved calls and named
warnings. Appearance, audio or behavior may differ; do not claim exact or fully
self-contained reproduction. Representable unresolved plugin links can be
serialized with failed assessments and warnings; the plugin may fail to load.
Host-safety protections still stop unsafe operations. Concrete inability to read
required input or construct/write any deliverable after available recovery can
also stop completion; not every input can produce output. Body overlays remain deferred. The identified mouth conflict uses
the finished export's material with a warning; unrelated mismatches remain
checked. Cached RaceMenu/Heels Fix lift is discarded while original footwear
adjustment metadata remains for the runtime.

## Install the follower and troubleshoot

Read the generated ZIP's instructions/dependencies, then install through the
user's mod manager only when authorized. A FOMOD chooses one variant. Use MO2
Replace when switching variants to avoid stale files. Required game/DLC,
retained masters and physics hosts depend on the capture/choices. SMP needs
its compatible installed runtime. Follower-scoped RSV rules need compatible
RSV/SPID facilities when applicable; OBody assignment/exclusion needs compatible
OBody/PDA at runtime. The builder emits configuration, installs none of those
facilities and edits no global JSON. Old saved OBody assignment/exclusion
state may need installed tools' supported follower-specific controls when
switching; ask before changing it. No custom DLL/PEX adapter is packaged.

Attempts/logs remain in LocalApplicationData / Lazybones Follower Slopper /
Builds. Private runtime extraction uses a hash-named temporary cache. Diagnose
with the named error and Build details. Do not delete broad caches, change
source projects/zaps, substitute captured geometry or edit global settings as
speculative repairs. Omission history is local builder evidence, not installer
README content. Building a package grants no source-asset redistribution rights.

BodySlide builds use compact private input/output paths and verified existing
Windows short aliases for their owned execution folders. User/install folders,
source XML and meshes remain unchanged. Short aliases are not available on all
filesystems. If the app reports an unsupported or unwritable BodySlide work
path, set `outputRoot` in `application.json` beside the EXE to a writable short
ASCII folder outside game, mod, input and application folders, then retry.
Create that small JSON file if absent; preserve any existing settings. This
changes build work storage, while the GUI's Save ZIP destination stays separate.
Keep prior attempts until finished. No administrator or global path setting is
required. This recovery does not diagnose an unrelated native crash.

## Rebuild from delivered source

`src/AGENT_GUIDE.md` is the source-packet guide master; the copy beside the EXE
is identical. `src/BUILD.txt` maintains the full command. Work inside delivered
`src/`, with Windows x64, PowerShell, pinned .NET SDK **8.0.422**, developer
Python **3.12+**, and the official Python **3.13.9** amd64 embeddable archive:
https://www.python.org/ftp/python/3.13.9/python-3.13.9-embed-amd64.zip

Its SHA-256 must be
`91D828C2DA3A029B41699E918674A0CB379C02CF20DAB9C501306885F837402A`.
The script verifies it and bundles .NET **8.0.28** plus selected Python runtime
components, including `_ctypes.pyd` and `libffi-8.dll` from that same pinned
archive for Windows path aliases and process/lease checks. Verify imports and
stage invocation through packaged Python, not just developer Python.
Adapt these example paths to your developer setup:

```powershell
./Gui/Build-Gui.ps1 -Python 'D:/Tools/Python/python.exe' -RuntimeArchive 'D:/Downloads/python-3.13.9-embed-amd64.zip' -Output 'D:/FreshBuild/LazybonesApplication'
```

Output must be fresh and must not alias source. `-Dotnet` can select the SDK
executable; `global.json` requires the pinned version. Online restore uses
NuGet. `-Offline` needs a populated cache with pinned packages and Windows
x64/.NET 8.0.28 runtime packs. Set `NUGET_PACKAGES` to your own isolated cache
if desired; default is the developer user's `.nuget/packages`. End users
need none of these developer prerequisites. No game files, private reports,
tests or fixtures are build inputs.

Expected output includes `Lazybones Follower Slopper.exe`, README and private
`build-state` intermediates: writer, stage payload and runtime ZIP. The EXE
embeds that payload. Build-state, bin/obj and caches are developer artifacts,
not public source. Editable code is in Gui/Foundation/Writer, Python stages
in Stages, packagers in tools, and portrait/ICO in `assets/branding/icon-v2`.

Keep `src/LICENSES.txt` and matching dependency-source access when redistributing.
`Lazybones-Follower-Slopper-0.1.12-thirdparty-source.zip` contains dependency
sources, full notices and binary/revision correspondence indexes. Published
upstream binaries were not independently rebuilt; their own prerequisites
apply. Mutagen upstream PreBuild deletes cache folders: use an isolated
upstream profile/cache. This guide adds no public release-packaging command
or unattended follower-build interface.

The Python native component metadata is in
dependencies/python-native-components.json. The matching v0.1.12 thirdparty-source
ZIP includes ctypes/libffi source, updated binary/component indexes and full
notices alongside the existing dependency sources. Preserve that complete
companion when redistributing application binaries.

Builds finish with warnings when usable output can be written safely, including
partial requested outputs or unresolved quality findings. Review Build details
and the generated install instructions: warnings may mean appearance or gameplay
defects, unavailable preset baking or assignment, or a plugin that cannot load.
Failed checks remain failed; warnings do not establish in-game success.

Existing-race builds keep the installed actor skeleton while preserving legitimate
skin, equipment and SMP mesh references. Custom races preserve captured skin tint
inputs. After a BodySlide failure, a fresh mesh pair is used only when independent
preset geometry checks pass; otherwise captured meshes remain a warned fallback.
Reporter-specific colour differences and native crash causes remain unconfirmed.

Partial-opacity skin tint and automatic saved reference scale are preserved.
Standalone equipment can preserve verified injected keyword identities; unresolved
keyword assignments offer keep, selected removal, or cancellation. Selections apply
consistently across Prebuilt and OBody outputs. BodySlide presets support both,
small and big endpoints with native document-order precedence.

MO2 startup supports default instance paths and profile-local or Documents INIs.
When automatic discovery needs help, select a validated instance configuration.
Quoted, escaped and inline-comment settings are handled consistently, and
discovery errors explain the available recovery actions.

Generated follower head parts, including extra parts, are non-playable.
Private skin names follow the configured follower name. Generated record IDs
use the selected follower/mod identity while preserving FaceGen bindings.

Saved armor/body material registrations are parsed before Continue. Empty and
nonselected branches do not block. Meaningful associations without proven
armor/addon/attached-mesh and material-layer agreement keep captured base
assets with explicit appearance warnings in settings, results and installation
instructions. Unknown bounded layouts report unknown appearance extent.
No saved armor material effect is guessed onto the head or an installed mesh.

Empty or no-effect RaceMenu armor material records no longer block Continue.
Unsupported saved armor/body material effects allow builds to continue with
explicit appearance warnings; captured base appearance is retained.

Advanced Skin offers explicit installed-RSV body, hands and feet material choices.
Captured/default remains the default and is retained with a warning if a chosen
skin becomes unavailable. Exported head/tint remain authoritative; a visible
head/body texture difference is possible. Both output checkbox labels are readable.

Generated humanoid races inherit ordinary armor compatibility. Copied wearable
armor keeps ordinary humanoid wearer support; private skin remains separate.
Authored beast/exceptional compatibility and existing-race output are preserved.
Compatibility does not guarantee arbitrary custom mesh or headgear fit.

Generated plugins omit unnecessary masters and unused private-race selectable tint
presets while preserving captured coloring. If a custom ground-model texture set
is missing from captured evidence, optional inventory preview/dropped presentation
may be omitted with a warning; equipped models and explicit retention are preserved.
This fallback does not repair the missing capture evidence.

If selected SMP hair calls a physics XML that is unavailable in the selected
setup, the build now completes with a warning and the hair without SMP physics,
instead of failing in the private head stage.
