# Sony-BURANO-MPC-2610-
Description

### Sony BURANO (`MPC-2610`) Firmware Decryption & CineAlta Architecture Comparison

Confirmed that the **Sony BURANO (`MPC-2610`)** CineAlta cinema camera firmware (`BODYDATA.DAT`, tested on Ver. 2.10 / build `2.16`) is built on the **CXD90057 (BIONZ XR)** platform paired with a **Xilinx Zynq FPGA** coprocessor, and can be cleanly decrypted using **`unixtract`** with existing 4th-gen keys!

#### Key Matrix Entry

| Body | Model Code | FW | Container | Crypter Key | FDAT Model ID |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BURANO** | `MPC-2610` | `2.10` (`2.16`) | `UFU` -> `FDAT` | **`CXD90057_k8`** | **`0x20040081`** (new CineAlta ID space) |

#### Decryption Details (`MPC-2610` BURANO)
*   **Tool used:** [`theubusu/unixtract`](https://github.com) (latest build with `CXD90057_k8` support).
*   **UFU wrapper handling:** Passing `BODYDATA.DAT` directly to `unixtract` works out of the box — it automatically skips the outer `89 55 46 55` `UFU` chunk header (`DATV`, `PROV`, `UDID`) and locates the `FDAT` payload at offset `0x4C`.
*   **Output:** Cleanly extracts `_header.bin`, `fs_1.bin` (`1,253,376` bytes), and `firmware.tar` (`724,584,960` bytes) with zero checksum errors.

#### Hardware & Partition Architecture (`firmware.tar` -> `partinf.conf`)
Inside `firmware.tar`, the partition layout (`/dev/nflasha1` – `nflasha30`) and firmware modules show how BURANO achieves internal 16-bit X-OCN RAW and ProRes recording on a `CXD90057` SoC:
*   **Main SoC (`CXD90057` / BIONZ XR):** Runs standard Sony Linux (`ext4` on `/dev/nflasha15` `usr`, `WBI2` warm boot image on `/dev/nflasha5`).
*   **Xilinx Zynq FPGA (`1040_zynq/BZynq1_1.bin`, `BZynq1_2.bin`):** Dedicated FPGA bitstream for real-time 16-bit **X-OCN LT** RAW and **Apple ProRes** hardware encoding from the 8.6K sensor.
*   **PCIe / CFexpress Type B pipeline:** Kernel modules in `/kmod/` (`pci_ep_zq.ko`, `pcieatu.ko`, `pcie-if.ko`, `nvme.ko`, `nvme-core.ko`) bridge the Zynq PCIe Endpoint directly to the NVMe CFexpress Type B slot.

#### Comparison with Sony VENICE 1 & VENICE 2
For reference, also inspected the official firmware packages for both VENICE bodies — neither uses `CXD90057` or the `UFU`/`FDAT` format:
*   **Sony VENICE (`MPC-3610` V6.30):** Plain `tar` archive (`ustar`) containing `property.xml` (`ProductID="VENICE"`, `enctype="type3"`) and an encrypted `VENICE/DATA23213` payload.
*   **Sony VENICE 2 (`MPC-3628` / `MPC-3626` V5.00):** Plain `tar` archive (`ustar`) codenamed `BERLIN`, containing `property.xml` (`ProductID="BERLIN"`, `enctype="type4"`) and an encrypted `BERLIN/DATA23213` payload.
