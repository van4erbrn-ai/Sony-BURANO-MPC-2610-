### Sony BURANO (`MPC-2610`) Firmware Decryption & CineAlta Architecture Analysis

Confirmed that the **Sony BURANO (`MPC-2610`)** CineAlta cinema camera firmware (`BODYDATA.DAT`, tested on Ver. 2.10 / build `2.16`) is built on the **CXD90057 (BIONZ XR)** platform (`aarch64`, Linux `4.9.337-scel`) paired with a **Xilinx Zynq UltraScale+ FPGA** coprocessor, and can be cleanly decrypted using **`unixtract`** with existing 4th-gen keys.

#### Key Matrix Entry

| Body | Model Code | FW | Container | Crypter Key | FDAT Model ID |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BURANO** | `MPC-2610` | `2.10` (`2.16`) | `UFU` -> `FDAT` | **`CXD90057_k8`** | **`0x20040081`** (new CineAlta ID space) |

#### Decryption Details (`MPC-2610` BURANO)
* **Tool used:** [`theubusu/unixtract`](https://github.com) (latest build with `CXD90057_k8` support).
* **UFU wrapper handling:** Passing `BODYDATA.DAT` directly to `unixtract` works out of the box — it automatically skips the outer `89 55 46 55` `UFU` chunk header (`DATV`, `PROV`, `UDID`) and locates the `FDAT` payload at offset `0x4C`.
* **Output:** Cleanly extracts `_header.bin`, `fs_1.bin` (`1,253,376` bytes), and `firmware.tar` (`724,584,960` bytes) with zero checksum errors.

#### Hardware & Recording Architecture (`firmware.tar` -> `nflasha15` / `1040_zynq`)
Inside `firmware.tar`, the partition table (`0300_partconf/partinf.conf`, `/dev/nflasha1` – `nflasha30`), kernel modules (`/kmod/`), and user-space libraries (`/lib/libBizMPR.so`) reveal how BURANO implements internal 16-bit X-OCN RAW and Apple ProRes recording on top of a `CXD90057` SoC:

* **Main SoC (`CXD90057` / BIONZ XR):** Runs standard Sony Linux (`ext4` root/usr on `/dev/nflasha15`, `WBI2` warm boot image on `/dev/nflasha5`).
* **Xilinx Zynq FPGA Coprocessor (`1040_zynq/BZynq1_1.bin`, `BZynq1_2.bin`):**
  * Connected to `CXD90057` as a **PCIe Gen3 Endpoint** — confirmed via `/kmod/pci_ep_zq.ko` matching **`pci:v000010EEd00009031`** (Xilinx Corporation, Device ID `0x9031`) with DMA bus mastering (`pcidma_connect`, `pcieatu.ko`).
  * Uses **Dynamic Partial Reconfiguration** (`MSGID_ZYNQ_PART_RCFG_READY_EVT`, `BIZ_MPR::ZynqAcsr` in `libBizMPR.so`) to switch FPGA bitstreams on the fly between real-time 16-bit **X-OCN LT** RAW (`VALUEID_CODEC_XOCN_LT`) and **Apple ProRes 422 / HQ / LT** (`VALUEID_CODEC_PRORES`) encoding.
  * Monitored directly by the camera OS (`ITEM_ID_L3_ZYNQ_TEMPERATURE` in `MenuData.xml`, `EVENT_MEDIA_MOUNT_ZYNQ_UP`).
* **CFexpress Type B Pipeline:** Kernel NVMe drivers (`nvme.ko`, `nvme-core.ko`) paired with `pci_ep_zq.ko` stream encoded X-OCN / ProRes MXF payloads directly over PCIe to the CFexpress Type B media slot. *(Note: This dedicated Xilinx Zynq hardware pipeline is why internal X-OCN/ProRes cannot be ported via firmware to `CXD90057` bodies lacking the FPGA, such as FX3/FX6).*

#### Comparison with Sony VENICE 1 & VENICE 2
For reference, also inspected the official firmware packages for both VENICE bodies — neither uses `CXD90057` or the `UFU`/`FDAT` format:
* **Sony VENICE (`MPC-3610` V6.30):** Plain `tar` archive (`ustar`) containing `property.xml` (`ProductID="VENICE"`, `enctype="type3"`) and an encrypted `VENICE/DATA23213` payload.
* **Sony VENICE 2 (`MPC-3628` / `MPC-3626` V5.00):** Plain `tar` archive (`ustar`) codenamed `BERLIN`, containing `property.xml` (`ProductID="BERLIN"`, `enctype="type4"`) and an encrypted `BERLIN/DATA23213` payload.
