# mu300-wlan-build

编译 `sprd_wlan_combo.ko`（SC2355 WiFi 驱动）的 GitHub Actions 环境。

## 用途

给 ZTE F50 / MU300（Unisoc UMS9620）编译打过补丁的 WiFi 驱动模块。

## 包含的补丁

上游 `dikeckaan/mu300-linux` 的 22 个 `wlan_combo-*.patch`，加上 `kanoqwq/mu300-linux` 的
`wlan_combo-zz-pcie-txc-reclaim.patch`（修复 TX 完成回执在 `sprd_alloc_work` 失败时永久丢失，
导致 TX credit 泄漏 → `edma_pending_q_buffer` 满 → SIPA 下行环溢出 → `downlink stalled`）。

对应上游 issue #498。

## 用法

Actions → build-sprd-wlan-combo → Run workflow

编译完成后下载 `sprd-wlan-combo-ko` artifact。

## 源码 pin

| | |
|---|---|
| 内核 | `Enceka/android_kernel_zte_ums9620_mifi_u30air` @ `b50db5b6224c11db42a246e8fcdaad1e1d59f478` |
| 模块 | `realme-kernel-opensource/realme_C51_C53_Narzo-N53-AndroidT-kernel-source` @ `4381465ccaf87fcf3215b9cd42f4a685df40e5e0` |

## 为什么单独建仓库

上游 fork 的 GitHub Actions 无法调度（`jobs=0`，永远 queued），
连最小 `echo` workflow 都跑不起来。独立仓库绕过这个限制。
