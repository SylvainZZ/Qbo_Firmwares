# Licence et provenance / License and provenance

Review date: 2026-12-19. Status: pending; no source release.

## Historical source

- Upstream: https://github.com/OpenQbo/qbo_arduino
- Original README: https://github.com/OpenQbo/qbo_arduino/blob/master/README (qbo_arduino v1.0, 2012, copyright Thecorpora Inc.).
- No repository-wide redistribution license was found in the upstream README or standard root LICENSE/COPYING files checked.
- The upstream files listed below have individual BSD three-clause notices, copyright 2011 TheCorpora. Preserve the full notices and applicable attribution in any future distribution.

## Inventory of the 19 candidate source files

| Candidate files | Count | Upstream license evidence |
| --- | ---: | --- |
| QBoard1Firm/ArduBot.cpp, ArduBot.h, serialProtocol.cpp | 3 | Full BSD notice in upstream; restore missing/truncated notices in current sources |
| QBoard1Firm/comands.h, motores.h, QBoard1Firm.ino, serialProtocol.h | 4 | BSD notices present; the historical sketch was QBoard1Firm.pde |
| QBoard2Firm/serialProtocol.cpp, serialProtocol.h | 2 | BSD notices present |
| QBoard2Firm/ArduBot.cpp, ArduBot.h, comands.h, QBoard2Firm.ino | 4 | Corresponding upstream files lack an explicit license notice; the historical sketch was QBoard2Firm.pde |
| QBoard1Firm/L3G4200D.cpp, L3G4200D.h, LIS35DE.cpp, LIS35DE.h | 4 | Historical equivalents under upstream libraries/L3G4200D and libraries/LIS35DE lack explicit notices |
| QBoard1Firm/LCD_Graphics.cpp, LCD_Graphics.h | 2 | Provenance and license not established |

Evidence for BSD notices: [QBoard1 ArduBot.cpp](https://github.com/OpenQbo/qbo_arduino/blob/master/sketchbook/QBoard1Firm/ArduBot.cpp), [QBoard1 serialProtocol.cpp](https://github.com/OpenQbo/qbo_arduino/blob/master/sketchbook/QBoard1Firm/serialProtocol.cpp), [QBoard2 serialProtocol.cpp](https://github.com/OpenQbo/qbo_arduino/blob/master/sketchbook/QBoard2Firm/serialProtocol.cpp).

Evidence for files without explicit license: [QBoard2 ArduBot.cpp](https://github.com/OpenQbo/qbo_arduino/blob/master/sketchbook/QBoard2Firm/ArduBot.cpp), [L3G4200D](https://github.com/OpenQbo/qbo_arduino/tree/master/libraries/L3G4200D), [LIS35DE](https://github.com/OpenQbo/qbo_arduino/tree/master/libraries/LIS35DE).

## Release prerequisites

- Identify third-party contributions and their applicable terms.
- Clarify redistribution rights for upstream files without notices; a public upstream repository alone is not evidence of a general open-source license.
- Identify provenance of LCD graphics and verify external dependency licenses before bundling any dependencies.
- Restore historical notices for QBoard1 without functional edits; preserve the original archives and document the changes.
- Confirm the license chosen for original new contributions with their authors.
- Do not claim a global license until these checks are resolved.

QBoard3 firmware and legacy programming tools are excluded. No firmware source, binaries, or third-party dependency archives are published at this stage.
