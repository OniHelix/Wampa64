# Third-party licensing

Wampa64's MIT license applies to its original code, not third-party libraries or game-derived material.

## Dependencies

Python: https://docs.python.org/3/license.html

Pygame-CE (LGPL-2.1-or-later): https://pypi.org/project/pygame-ce/2.5.8/ ; source and build instructions: https://github.com/pygame-community/pygame-ce

NumPy (BSD-3-Clause and bundled component licenses): https://numpy.org/doc/stable/license.html

PyInstaller (GPL with distribution exception): https://pyinstaller.org/en/stable/license.html

Tcl/Tk and SDL-family libraries retain their respective upstream licenses.

## Rebuilding with a modified library

Extract Wampa64_D6_Source.zip. Use Python 3.12 on the target platform and follow .github/workflows/build.yml for native codec compilation and packaging. Install the dependency versions recorded by the matching build's licensing inventory. To replace pygame-ce, build a wheel from the corresponding upstream source with your modifications, uninstall the original pygame-ce package, install your wheel, and run the packaging steps without reinstalling the original wheel. Wampa64 imposes no restriction on reverse engineering for debugging modifications to LGPL components.

## Microsoft Visual C++ runtime (Windows only)

The Windows build retains vcruntime140.dll, vcruntime140_1.dll and msvcp140.dll as runtime dependencies. These are proprietary Microsoft components, not covered by Wampa64's MIT license. Windows Universal CRT and Core API system DLLs are excluded from the packaged executable.

Microsoft redistribution documentation: https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files
Supported redistributables: https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist

Consult the applicable Visual Studio license and REDIST list for the exact toolset supplying each file. The build's microsoft-runtime-audit.json records candidate SDK matches; a matching hash alone does not establish redistribution authorization. Do not distribute unresolved runtime copies publicly until their origin and applicable permission have been established.

## Using the licensing archive

Use Wampa64-Licenses.zip from the same build as your executable. Its platform directories contain dependency inventories, upstream notices, source archives and collection reports. Source candidates and checksum matches are evidence for review, not a blanket assertion of corresponding-source compliance. Retain the original source archives, patches, build recipes and notices when redistributing covered components.

## Release compliance status

This document is preliminary, not a complete distribution notice or source offer. Exact native library source versions, complete license texts, durable corresponding source availability, and the modified-library rebuild procedure must be verified before public binary distribution. Game-derived assets require separate review.


## Verified build evidence

Workflow 49217616692 (commit 35298b7) passed on Windows x64, Linux x64, macOS Intel and macOS Apple Silicon. The matching licensing archives contain source collection reports, wheel binary correspondence, modified-library packaging tests, loaded SDL_mixer image path and SHA-256 verification, and a 15-second rebuilt GUI process startup test. These tests do not establish full GUI functionality, ROM round-trip correctness, or reproducibility of every native library.

## Final binary-to-input verification

Workflow 49227415529 (commit bf3f7f8) verified all 522 audited native dependency entries: Windows 99 and Linux 165 by exact SHA-256, macOS Intel and Apple Silicon 129 each by architecture-specific executable text section comparison. The two macOS application launchers are separately classified. Text section equivalence is not whole-file equivalence or proof of source correspondence.

## Outstanding provenance and distribution review

- Windows legacy FreeType: version 2.11.1 is established by headers and embedded build path; upstream tagged source is archived, but historical local patches and exact build configuration are not established.
- Windows legacy PortMidi: original prebuilt package and header evidence identify the distributed binary; exact historical source revision remains unknown. Verify the applicable permissive notice rather than assuming a source-delivery obligation.
- macOS Pygame: publisher revision and 26 recipe source checksums per architecture are verified; this is not a reproducible binary build or exhaustive dependency-to-source mapping.
- Linux: locally built Pygame and SDL_mixer evidence is retained; binary-to-input matching is complete; review exact Ubuntu source package coverage and applicable notices.
- Python, NumPy and their native dependencies: retain the exact runtime and wheel provenance reports and review applicable source obligations for bundled components; binary-to-input matching is complete.
- Microsoft runtime: official Visual Studio redistributable binary origin and packaged hashes are verified; distributor eligibility and applicable redistribution terms still require review.
- Game-derived assets: separate rights review is required.

The release must remain a draft pending resolution of applicable distribution requirements. A successful CI run is not legal clearance.


## Distribution obligations by license family

- Permissive components (including BSD, MIT, zlib and applicable FreeType or PortMidi terms): preserve the actual copyright, license and disclaimer notices required by the selected upstream license. A missing historical source revision alone does not establish a violation of a notice-only license.
- LGPL components: provide the applicable license texts, corresponding library source including modifications and relevant build scripts, and a compliant mechanism for replacing or relinking the library. The frozen replacement and rebuilt startup tests are supporting evidence, not a substitute for these obligations.
- GPL components, if any: determine the exact license and exception, if applicable, and satisfy its corresponding-source and distribution conditions. PyInstaller's bootloader exception does not automatically extend to other GPL libraries.
- Proprietary components: establish redistribution permission under the actual applicable terms. Source archives do not confer that permission.

Use the exact notices included with the matching dependency distributions, not a generic license-family label. Keep the matching licensing archive available alongside each distributed binary release.


## Recipient rebuild procedure and verified scope

Use the platform directory in the matching Wampa64-Licenses.zip. Extract rebuild/Wampa64_D6_Source.zip into a fresh working directory, copy rebuild/Wampa64.spec and rebuild/rebuild.py into it, and create a Python 3.12 virtual environment of the matching architecture. Follow rebuild/build.yml for the platform compiler, native codec, dependencies and exact recorded versions. Install the recorded PyInstaller and hook versions. Replace runner-specific paths in the archived spec with local paths. Build the modified dependency from the supplied source and platform recipes; for native dependencies inside a wheel, rebuild that wheel or replace its compatible native library before freezing. Run python rebuild.py --wheel /absolute/path/to/modified.whl. Do not rerun dependency installation after installing the modified wheel. The output is in dist-modified. Keep the original distribution separately.

On Linux, the SDL_mixer 2.8.1 source, CMake options, modified source example and build logs are supplied in the matching inventory. Workflow 49240143861 verified compilation from modified source, exact embedded library SHA-256, execution of the modified function through a test-only runtime hook, and GUI process startup. Windows and macOS tests established binary replacement and rebuilt startup, not source recompilation of every covered dependency.

For macOS, use the archived pygame-ce publisher revision and buildconfig/macdependencies/build_mac_deps.sh with its referenced native recipes, target architecture and deployment target. For Windows x64, use the archived pygame-ce Windows build scripts and recorded prebuilt provenance; the SDL_image fork source is separately archived. Preserve required notices from the original prebuilt packages. Do not treat historical FreeType or PortMidi revision uncertainty as an automatic source obligation under permissive terms; confirm the actual applicable notices and license choice. Other native components with copyleft terms require their own corresponding-source assessment.

The supplied rebuild materials are intended to permit modification and relinking without requiring access to Wampa64's GitHub account. The procedure is not a guarantee that every historical upstream binary can be reproduced. In particular, exact Windows prebuilt transitive copyleft source provenance and exhaustive macOS native source coverage remain unresolved. Do not publish the draft on the strength of this procedure alone.
