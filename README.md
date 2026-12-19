# Qbo Firmwares

Community project for the legacy Q.bo robot QBoard1 and QBoard2 firmware, used with ROS 2 Humble.

## Référence / Reference

| Board | Firmware version (source) | Serial baud rate | Status |
| --- | --- | --- | --- |
| QBoard1 | 3 | 500000 | Installed version confirmed by project owner |
| QBoard2 | 2 | 115200 | Installed version confirmed by project owner |

QBoard3 (original power controller) remains unchanged and is outside this repository's scope.

## État de publication / Publication status

Documentation only for now. The complete source archives are preserved separately while upstream and third-party redistribution rights are checked. No firmware has been compiled, flashed or modified functionally during this audit. This repository is not yet a buildable firmware release.

The historical sources are available at [OpenQbo/qbo_arduino](https://github.com/OpenQbo/qbo_arduino). The 2011 TheCorpora BSD three-clause notices found in individual files must be preserved. Some upstream files have no explicit license notice; the root README gives a copyright credit but does not state a repository-wide license. No global license is asserted here. See [LICENSES.md](LICENSES.md) for the ongoing review.

## ROS 2

Related software: [Qbo_A608-Orin-Nx16G_ROS2](https://github.com/SylvainZZ/Qbo_A608-Orin-Nx16G_ROS2).

The objective is to document and preserve the existing hardware functionality before making any changes. The QBoard2 programming procedure requires particular care because the board has no bootloader.
