# 慕容显示增强 v2.9.52

本版修复 ColorOS 17.0.2.300 OTA 后真实出现的刷新率切档异常、DTBO 超频失效与卸载阻塞，并收敛 RMX5200 默认注入档位，避免新固件无法开机。

## 显示稳定性

- **刷新率切换不再乱闪、停错档位**：KernelSU 的开机 BusyBox ash 中 `grep` 不支持 `-a -b -o`，旧脚本搜索完整指令签名始终失败，落入过期构建契约 `rejected:source_contract_12`。现显式使用 `/system/bin/grep`，按实际 `SurfaceFlinger` 指令动态定位动画投票与 AP-scale 分支，优先于任何旧哈希缓存；原始与已修补的指令都能识别。
- 真机重启确认补丁 `state=active:boot_verified`、bind mount 生效；120/144/155/165Hz 切换全程保持 1440×3136、group=0，无 1080 组、420 DPI 或 103Hz 乱跳；165→120 经 165→155→144→120 正常回退，165→155、165→144 正确落档。
- **DTBO 多 cell 项目 ID**：新固件 `oplus,project-id = <0x60c8 0x6030>` 以前只读第一格导致全部 DTS 被跳过、超频 timing 丢失。`process_dts` 现遍历整个 cell 列表并保留未知/无关 ID 拒绝。
- **默认档位收敛**：ColorOS 17.0.2.300 实测整组 8 档（含175/180Hz）可能卡 fastboot。默认清单改为已验证可启动的 **123/150/155/160/165/170Hz** 六档；175/180 不再默认注入，原厂 DTBO 校验与自定义档位工作区保留。

## 卸载与验证

- `uninstall.sh` 移除会一直等待物理按键的 `getevent -qlc` 音量键确认；卸载后直接恢复原厂 DTBO/清理，由真实无按键卸载与重启路径验证。
- 验证 DRM-KO 在新内核 6.12.69 上的符号契约适配与加载（`applied=Y`、`failure_code=0`，WQHD 模式 8→10）；验证 WebUI 从原厂 DTBO 添加 170Hz、打包刷入、重启生效后再移除。
- 更新并运行设备型号识别、档位清单、ADFR 映射、SurfaceFlinger 动态定位/旧契约失效、卸载恢复等回归；Windows/Linux 换行、源码指纹、公共包私有载荷泄漏审计继续由 CI 执行。
- 付费授权组件不包含在公共免费包中，授权与 Premium 载荷边界不变。