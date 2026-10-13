These are devices that are not supported. For most of them support is unlikely to ever happen, and if then only through reverse engineering efforts as vendors are only officially supporting a small subset of devices.

If there is a reverse engineering effort, please link it from this page.

### USB Devices

Adding devices to this list is important in order to [generate](https://gitlab.freedesktop.org/libfprint/libfprint/-/blob/master/tests/hwdb-check-unsupported.py) the hwdb of devices for which enabling (via systemd or the library itself) the auto-suspend mode, not to make the device to leak power.

Please see [Adding-Device-Information](/Adding-Device-Information) for some additional information.

Vendor IDs:

* `047d`: Kensington
* `04e8`: Samsung Electronics Co., Ltd
* `04f3`: Elan Microelectronics Corp.
* `05ba`: Digital Persona
* `06cb`: Synaptics Inc.
* `08ff`: AuthenTec, Inc.
* `0a5c`: Broadcom
* `0bda`: Realtek
* `10a5`: FPC (was: Smartlink Ltd.)
* `138a`: Validity (acquired by Synaptics Inc.)
* `147e`: Upek
* `1491`: Futronic
* `16d1`: Suprema Inc.
* `1c7a`: Egistec
* `1d6b`: Mantra Softech
* `2541`: Chipsailing
* `27c6`: Goodix
* `2808`: Focal-systems.Corp
* `298d`: NEXT Biometrics
* `2df0`: CanvasBio
* `3274`: Microarray Technology
* `33a7`: OMS / OFilm
* `3538`: Power Quotient International Co., Ltd

The `Included in` column is not meant to be complete. It is likely that similar models will have use the same chipset.

<!--
  Please keep sorted by USB ID (Vendor ID:Product ID)

If you have the same hardware, feel free to add your laptop to "included in". If you would like to collaborate more on development, you can create a device-specific page and collect more information there.

Please refrain from creating issues in libfprint unless there is concrete ongoing work. The issue tracker is a tool for core maintainers. Community requests against the libfprint component will *not* result in driver development by core maintainers.

As such, adding driver requests to the libfprint issue tracker results in an increased burden and workload for maintainers without any benefit to you as user.
-->

| USB ID | Included in | Notes/Issue |
|--------|-------------|-------------|
|  |  | Mantra MFS100, SDK: https://download.mantratecapp.com/Forms/UserDownload |
| [006b:00da](Devices/006b%3A00da) |  | (from libfprint#309) |
| [0413:2766](Devices/0413%3A2766) |  | (from libfprint#571) |
| [045e:0815](Devices/045e%3A0815) |  | (from libfprint#432) |
| [047d:00f2](Devices/047d:00f2) | External (USB) | [Kensington VeriMark Desktop Fingerprint Key (USB)](https://www.kensington.com/p/products/data-protection/fingerprint-security-keys/verimark-desktop-fingerprint-key/) / https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/575 (likely using Synaptics FS7600 sensor) |
| [047d:8054](Devices/047d:8054) | External (USB) | [Kensington VeriMark IT Fingerprint Key (USB)](https://www.kensington.com/p/products/data-protection/fingerprint-security-keys/verimark-it-fingerprint-key-fido2-webauth-windows-hello-and-windows-hello-for-business-K64704WW-2/) / https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/590 (likely using Synaptics FS7600 sensor) |
| [047d:8055](Devices/047d:8055) | External (USB) | [Kensington VeriMark Guard Fingerprint Security Key (USB)](https://www.kensington.com/p/products/data-protection/fingerprint-security-keys/verimark-guard-usb-a-fingerprint-security-key-fido2-webauthnctap2-fido-u2f-cross-platform/) / https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/590 (likely using Synaptics FS7600 sensor) |
| [0483:2016](Devices/0483%3A2016) |  | (from libfprint#62 & libfprint#30 & libfprint#25 & libfprint#67 & libfprint#502) |
| [04e8:730b](Devices/04e8:730b) | Samsung Galaxy Book flex 15,6" |  |
| [04f2:b61e](Devices/04f2%3Ab61e) |  | (from libfprint#131) |
| [04f3:036b](Devices/04f3:036b) |  |  |
| [04f3:0c00](Devices/04f3:0c00) | HP 14m |  |
| [04f3:0c4c](Devices/04f3:0c4c) | HP ENVY x360 | Reverse engineering in progress https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/406 |
| [04f3:0c57](Devices/04f3:0c57) | Lenovo IdeaPad 3-15ARE05 |  |
| [04f3:0c5a](Devices/04f3:0c5a) | Surface Laptop Go |  |
| [04f3:0c5e](Devices/04f3:0c5e) | HP Probook 450 G8 |  |
| [04f3:0c60](Devices/04f3:0c60) | Lenovo Optical Mouse |  |
| [04f3:0c6c](Devices/04f3:0c6c) | ASUS ExpertBook B1400CEPEY | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/423 |
| [04f3:0c70](Devices/04f3:0c70) | Redmi Book Pro, 14" AMD |  |
| [04f3:0c72](Devices/04f3:0c72) | Acer Swift 3 SF314-43 |  |
| [04f3:0c77](Devices/04f3:0c77) |  | partially works https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/510 https://github.com/Depau/Elan-Fingerprint-0c4c-PoC/issues/2 |
| [04f3:0c7c](Devices/04f3:0c7c) |  | works with WIP branch https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/648 |
| [04f3:0c7f](Devices/04f3:0c7f) | Acer Swift 3 |  | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/554
| [04f3:0c80](Devices/04f3:0c80) | ELAN:ARM-M4 - Surface Laptop Go 2 |  | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/637
| [04f3:0c85](Devices/04f3:0c85) | ELAN:ARM-M4 ACER Aspire Vero |  | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/637
| [04f3:0c8a](Devices/04f3:0c8a) | |  | 
| [04f3:0c8e](Devices/04f3%3A0c8e) |  | (from libfprint#751 & libfprint#750 & libfprint#778 & libfprint#779) |
| [04f3:0c90](Devices/04f3:0c90) | ELAN:ARM-M4 ASUS Vivobook |  | |
| [04f3:0ca2](Devices/04f3%3A0ca2) |  | (from libfprint#791) |
| [04f3:24cc](Devices/04f3%3A24cc) |  | (from libfprint#594) |
| [04f3:2706](Devices/04f3:2706) | Asus Zenbook Pro UX580 |  |
| [04f3:3032](Devices/04f3:3032) | ASUS ZenBook UX330CA | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/465 |
| [04f3:3057](Devices/04f3:3057) | ASUS VivoBook Pro 15 N580GD |  |
| [04f3:3058](Devices/04f3%3A3058) |  | (from libfprint#594) |
| [04f3:3066](Devices/04f3%3A3066) |  | (from libfprint#480) |
| [04f3:3087](Devices/04f3%3A3087) |  | (from libfprint#399) |
| [04f3:309f](Devices/04f3%3A309f) |  | (from libfprint#593) |
| [04f3:30c6](Devices/04f3%3A30c6) |  | (from libfprint#674) |
| [04f3:3104](Devices/04f3:3104) | ASUS Vivobook f571gt- al318t | partially works: https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/483 |
| [04f3:310d](Devices/04f3:310d) | ELAN7006 |  |
| [04f3:3128](Devices/04f3:3128) | ELAN/FA461D-2203 |  | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/576
| [04f3:3195](Devices/04f3%3A3195) |  | (from libfprint#811) |
| [04f3:31fc](Devices/04f3%3A31fc) |  | (from libfprint#725) |
| [04f3:3201](Devices/04f3%3A3201) |  | (from libfprint#803) |
| [04f3:3212](Devices/04f3%3A3212) |  | (from libfprint#807 & libfprint#616) |
| [05ba:000e](Devices/05ba:000e) | DigitalPersona 5300 | |
| [05c8:03c0](Devices/05c8%3A03c0) |  | (from libfprint#141) |
| [06cb:0051](Devices/06cb:0051) | | |
| [06cb:0081](Devices/06cb:0081) | lenovo Yoga 720 |  |
| [06cb:0088](Devices/06cb:0088) | External, Validity90 project is relevant | Match-on-host |
| [06cb:008a](Devices/06cb:008a) | Toshiba B2B-range X30-D and X40-D |  |
| [06cb:009a](Devices/06cb:009a) | lenovo yoga gen3 | https://github.com/nmikhailov/Validity90/issues/34 |
| [06cb:009b](Devices/06cb:009b) | MSI Prestige 14 A10RB | Support requires reverse engineering |
| [06cb:00a1](Devices/06cb:00a1) | Validity90 |  |
| [06cb:00a2](Devices/06cb:00a2) | Validity90 |  |
| [06cb:00a8](Devices/06cb:00a8) | Clevo Laptops |  |
| [06cb:00b7](Devices/06cb:00b7) | HP Probook 450 G6, HP Zbook 17 G6) |  |
| [06cb:00bb](Devices/06cb:00bb) | HP Spectre x360 - 13 -ap0xxxxx |  |
| [06cb:00bc](Devices/06cb:00bc) | dell latitude 7200 |  |
| [06cb:00be](Devices/06cb:00be) | Thinkpad C740, Yoga | functioning workaround at: https://github.com/Popax21/synaTudor |
| [06cb:00c7](Devices/06cb%3A00c7) |  | (from libfprint#660) |
| [06cb:00c9](Devices/06cb:00c9) | HP device? |  |
| [06cb:00cb](Devices/06cb:00cb) | HP Pavlion X360 |  |
| [06cb:00d8](Devices/06cb:00d8) | HP ProBook 430 G7 |  |
| [06cb:00da](Devices/06cb:00da) | ThinkPad E14 | Not supported by `synaptics` driver |
| [06cb:00dc](Devices/06cb:00dc) | Acer Spin 3, SP313-51N | Possibly only missing the Linux enabled firmware |
| [06cb:00e4](Devices/06cb:00e4) | Acer ConceptD CC314-72 |  |
| [06cb:00e7](Devices/06cb:00e7) | HP Envy x360 - 13" - ay0xxxx | Added then reverted at request of Synaptics. |
| [06cb:00fd](Devices/06cb:00fd) | Lenovo Thinkbook 15 G13 | Different sensor |
| [06cb:00ff](Devices/06cb:00ff) | HP Spectre x360 2-in-1 Laptop 16-f1xxx | Different sensor |
| [06cb:0102](Devices/06cb%3A0102) |  | (from libfprint#794 & libfprint#624) |
| [06cb:ce67](Devices/06cb%3Ace67) |  | (from libfprint#833) |
| [06cb:ceef](Devices/06cb%3Aceef) |  | (from libfprint#797) |
| [08ff:3400](Devices/08ff%3A3400) |  | (from libfprint#55) |
| [0a5c:5801](Devices/0a5c:5801) | Dell Latitude E6530 |  |
| [0a5c:5802](Devices/0a5c:5802) | Dell Precision M4800 | Broadcom Corp. BCM5880 Secure Applications Processor with fingerprint touch sensor |
| [0a5c:5805](Devices/0a5c:5805) | Dell Latitude e5470 |  |
| [0a5c:5834](Devices/0a5c:5834) | Dell Latitude 7480 |  |
| [0a5c:5840](Devices/0a5c:5840) |  |  |
| [0a5c:5841](Devices/0a5c:5841) |  |  |
| [0a5c:5842](Devices/0a5c:5842) | Dell Precision 7550 |  |
| [0a5c:5843](Devices/0a5c:5843) | Dell Latitude 7300 |  |
| [0a5c:5844](Devices/0a5c:5844) |  |  |
| [0a5c:5845](Devices/0a5c:5845) |  |  |
| [0a5c:5860](Devices/0a5c:5860) |  |  |
| [0a5c:5863](Devices/0a5c:5863) |  |  |
| [0a5c:5864](Devices/0a5c:5864) | Broadcom Corp. 58200 |  |
| [0a5c:5865](Devices/0a5c:5865) |  |  |
| [0a5c:5866](Devices/0a5c:5866) |  |  |
| [0a5c:5867](Devices/0a5c:5867) |  |  |
| [0bda:0129](Devices/0bda%3A0129) |  | (from libfprint#253 & libfprint#500 & libfprint#293 & libfprint#592 & libfprint#215 & libfprint#345) |
| [0bda:5812](Devices/0bda:5812) | Lenovo Yoga 9i 14ITL | |
| [10a5:0007](Devices/10a5:0007) | LG GRAM 2018 | Apparently supported on Android, Some more information at https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/137 |
| [10a5:9200](Devices/10a5:9200) | Xiaomi notebook pro x (2021) |  |
| [10a5:9201](Devices/10a5:9201) | RedmiBook 14 Pro 2022 | |
| [10a5:9800](Devices/10a5:9800) | ThinkPad E14 |  |
| [10a5:a120](Devices/10a5:a120) | |  |  https://gitlab.freedesktop.org/libfprint/wiki/-/issues/100
| [10a5:a900](Devices/10a5:a900) | magikbook 14x |  | 
| [10a5:a921](Devices/10a5:a921) | Honor Magicbook x16 plus 2024 |  | 
| [10a5:e340](Devices/10a5:e340) | Acer Swift 3 OLED (SF314-71-56U3) | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/585 |
| [1188:9545](Devices/1188:9545) |  |  |
| [138a:0006](Devices/138a%3A0006) |  | (from libfprint#107) |
| [138a:0007](Devices/138a:0007) |  | USB dump in https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/69 |
| [138a:003a](Devices/138a:003a) | HP 640 G4 Notebook | VFS495 |
| [138a:003c](Devices/138a:003c) | HP EliteBook 8560w | VFS471 |
| [138a:003d](Devices/138a:003d) | HP EliteBook 8770w | VFS491 |
| [138a:003f](Devices/138a:003f) | HP Zbook 15 G2<br>HP Probook 430 |  |
| [138a:0090](Devices/138a:0090) |  | [validity 90-based libfprint](https://github.com/3v1n0/libfprint) |
| [138a:0092](Devices/138a:0092) | HP EliteBook 1040 G4 |  |
| [138a:0094](Devices/138a:0094) |  | Was listed in the udev rule generator. |
| [138a:0097](Devices/138a:0097) | thinkpad t470p |  |
| [138a:009d](Devices/138a:009d) |  | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/541 |
| [138a:00a6](Devices/138a:00a6) | Dell Latitude 3490 |  |
| [138a:00ab](Devices/138a:00ab) | HP EliteBook 1030 x360 G3 |  |
| [147e:1002](Devices/147e:1002) |  |  |
| [1491:0088](Devices/1491:0088) |  |  |
| [16d1:1027](Devices/16d1:1027) |  |  |
| [1c7a:0300](Devices/1c7a:0300) | Acer Swift 1 (SF114-32-P78E)? | https://github.com/indev29/egis0570 |
| [1c7a:0575](Devices/1c7a:0575) | Acer Swift 3 |  |
| [1c7a:0576](Devices/1c7a:0576) | Lenovo Yoga Line |  |
| [1c7a:0577](Devices/1c7a:0577) | GTR5 mini | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/524 |
| [1c7a:057e](Devices/1c7a:057e) | Samsung GalaxyBook Pro 360 | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/470 |
| [1c7a:05a5](Devices/1c7a%3A05a5) |  | (from libfprint#635) |
| [1c7a:05aa](Devices/1c7a%3A05aa) |  | (from libfprint#737 & libfprint#776) |
| [1c7a:0801](Devices/1c7a%3A0801) |  | (from libfprint#57) |
| [2541:0236](Devices/2541:0236) | External, GPD Win Max 2, AYANEO 2 | Work in progress, help needed, working POC, [issue 610](https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/610)|
| [2541:9711](Devices/2541:9711) | External, GPD Win Max 2, AYANEO 2 | Work in progress, help needed, working POC, [issue 610](https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/610)|
| [27c6:5042](Devices/27c6:5042) | External | USB dumps in https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/190 |
| [27c6:5110](Devices/27c6:5110) | HUAWEI MateBook D 14 AMD<br>HUAWEI MateBook D 15 AMD | Work in progress. An issue is openned at libfprint#376. See [27c6:5110](Devices/27c6:5110) for more info. |
| [27c6:5117](Devices/27c6:5117) | MagicBook 2019 R7<br>Huawei Matebook 13 2020 |  |
| [27c6:5120](Devices/27c6:5120) | Matebook D16 |  |
| [27c6:5125](Devices/27c6:5125) | HONOR HYM-WXX MagicBook 16 |  |
| [27c6:5201](Devices/27c6:5201) | ASUS ZenBook S UX391FA-AH001T | Some USB dump linked in https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/155 |
| [27c6:521d](Devices/27c6:521d) | ASUS Zephyrus-G14 |  |
| [27c6:5301](Devices/27c6:5301) |  | USB dumps in https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/161 |
| [27c6:530c](Devices/27c6:530c) | Dell G5 15 5590 | USB dumps in https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/183 |
| [27c6:532d](Devices/27c6:532d) | Dell XPS 13 7390 2-in-1 |  |
| [27c6:5335](Devices/27c6:5335) | Dell XPS 9305 |  |
| [27c6:533c](Devices/27c6:533c) | Dell XPS 13 9300<br>Dell XPS 15 9500 |  |
| [27c6:5381](Devices/27c6:5381) |  |  |
| [27c6:5385](Devices/27c6:5385) | Dell XPS 13 9370 | USB dumps in https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/43 |
| [27c6:538c](Devices/27c6:538c) | Dell Inspiron 17 7000 | USB dumps in https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/187 |
| [27c6:538d](Devices/27c6:538d) | Dell Inspiron 17 7000 |  |
| [27c6:5395](Devices/27c6:5395) | Dell XPS 7590 |  |
| [27c6:5503](Devices/27c6:5503) | Lenovo ThinkPad E14 |  |
| [27c6:550a](Devices/27c6:550a) | Lenovo ThinkPad E15 |  |
| [27c6:550c](Devices/27c6:550c) | Lenovo Yoga 9 14IAP7 |  |
| [27c6:5584](Devices/27c6:5584) | yoga 730-13IWL 81JR | USB dumps in https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/138 |
| [27c6:55a2](Devices/27c6:55a2) | Ideapad 5 |  |
| [27c6:55a4](Devices/27c6:55a4) | Thinkpad E14<br>Thinkbook 13s-IWL | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/527 |
| [27c6:55b4](Devices/27c6:55b4) | ThinkPad L14<br>Lenovo Flex 81SS<br>Lenovo Yoga C940 | USB dumps in https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/173 |
| [27c6:5740](Devices/27c6:5740) | Teclast F6 Pro |  |
| [27c6:581a](Devices/27c6:581a) | Mi RedmiBook Pro |  |
| [27c6:589a](Devices/27c6:589a) | Mi RedmiBook 15 2022 Pro | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/550 |
| [27c6:5e0a](Devices/27c6:5e0a) | realme book MP |  |
| [27c6:5f10](Devices/27c6:5f10) | Honor MagicBook X16Pro Ryzen 7 7840HS |  |
| [27c6:5f91](Devices/27c6:5f91) | Honor Magicbook Art 14 |  |
| [2808:06fc](Devices/2808%3A06fc) |  | (from libfprint#827) |
| [2808:6652](Devices/2808%3A6652) |  | (from libfprint#746) |
| [2808:9338](Devices/2808:9338) |  |  |
| [2808:9348](Devices/2808:9348) |  | https://gitlab.freedesktop.org/libfprint/wiki/-/issues/105 |
| [2808:93a9](Devices/2808:93a9) | External | Product: «FT9201Fingerprint.̚», Manufacturer: «Focal-systems.Corp»<br>https://aliexpress.ru/item/1005001479593414.html<br>Product title: «USB Fingerprint Reader Module for Windows 7、8、10 、11 Hello, Biometric Scanner padlock for Laptops & PC»<br>USB dumps: [2808_93a9.txt](uploads/90417bdcab58c3a9372b5b7316c4b561/2808_93a9.txt) |
| [2808:a553](Devices/2808:a553) | Focaltech FT9365, Asus VivoBook | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/665 |
| [2808:a573](Devices/2808%3Aa573) |  | (from libfprint#826) |
| [2808:a658](Devices/2808:a658) | Asus Vivobook K6500zc |  |
| [2808:c652](Devices/2808:c652) |  | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/655 |
| [298d:2033](Devices/298d:2033) | Fujitsu Laptop |  |
| [2df0:0003](Devices/2df0:0003) | CanvasBio CB2000 | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/509 |
| [3274:9008](Devices/3274%3A9008) |  | (from libfprint#820) |
| [3274:b012](Devices/3274%3Ab012) |  | (from libfprint#659) |
| [33a7:2388](Devices/33a7%3A2388) |  | (from libfprint#577) |
| [3538:0930](Devices/3538:0930) | External |  |

### SPI Devices

SPI device support is experimental. The following devices are currently not supported.

| ACPI ID | Device Tree Compatible | Included in | Notes/Issue |
|---------|------------------------|-------------|-------------|
|  |  | ASUS UX550GE | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/152 |
|  | fpc,fpc1020 | Xiaomi Mi Note 2, many other Android phones | Android kernel driver: https://github.com/SanniZ/fpc1020-driver. On many devices this is controlled by a trusted app, which limits direct SPI access to the secure world. |
| `BF63112` |  |  | (from libfprint#793) |
| `ELAN079C` | | | |
| `ELAN7001` |  | It seems somewhat working: https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/571  |
| `ELAN7002` |  | Asus Vivobook | Driver is in theory complete, but this device hasn't been encountered in the wild to test and add it to the ID list. ( https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/264) |
| `ELAN7006` |  |  | (from libfprint#712) |
| `GDIX51C0` |  | Huawei MateBook 16S | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/548 |
| `GXFP5187` |  |  | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/112 |
| `GXFP51B7` |  | Huawei Matebook X Pro | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/307 (contains link to decoded SSDT) |
| `MAFP8800` |  |  | (from libfprint#801) |
| `SYNA8003` |  | Huawei MateBook 16S | https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/531 | 
| `SIL06250` | | Matebook 14 2024, Silead 6250 | libfprint#809