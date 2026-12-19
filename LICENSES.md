# Licence et provenance / License and provenance

Review date: 2026-12-19. Status: original contributions licensed; historical redistribution review pending; no source release.

## Licence des contributions originales / License of original contributions

On 2026-12-19, the project owner (SylvainZZ) confirmed that his firmware modifications were developed by him with AI assistance, and explicitly selected BSD-3-Clause for his original contributions. This grant applies only to material for which he holds the necessary rights. It does not relicense historical OpenQbo code or files of uncertain provenance. Original copyright and license notices must be retained. The copyright year below records this licensing declaration; it does not establish the creation year of all earlier contributions.

The full license text is reproduced at the end of this document. SPDX identifier: `BSD-3-Clause`.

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

- The owner confirms that his modifications are his own; verify the separate provenance of the LCD graphics and historical third-party files.
- Clarify redistribution rights for upstream files without notices; a public upstream repository alone is not evidence of a general open-source license.
- Identify provenance of LCD graphics and verify external dependency licenses before bundling any dependencies.
- Restore historical notices for QBoard1 without functional edits; preserve the original archives and document the changes.
- Completed: original contributions licensed BSD-3-Clause by the project owner.
- Do not claim a global license until these checks are resolved.

QBoard3 firmware and legacy programming tools are excluded. No firmware source, binaries, or third-party dependency archives are published at this stage.

## BSD-3-Clause — original contributions of SylvainZZ only

Copyright (c) 2026 SylvainZZ

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
