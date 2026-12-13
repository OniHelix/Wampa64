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

## Release compliance status

This document is preliminary, not a complete distribution notice or source offer. Exact native library source versions, complete license texts, durable corresponding source availability, and the modified-library rebuild procedure must be verified before public binary distribution. Game-derived assets require separate review.
