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
