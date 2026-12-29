# luci-app-tr3600-switch

一个适用于 **Cudy TR3600 / TR3000** 及兼容 OpenWrt / ImmortalWrt 便携路由器的轻量级 LuCI 插件，用于自定义机身侧边物理拨动开关（`BTN_0` / `EV_SW`）的触发动作。

## 功能特性

- **实时硬件状态**：在 LuCI 页面中实时读取 GPIO 显示当前物理开关位置（`ON` / `OFF`），并提供「测试开启动作」「测试关闭动作」按钮。
- **丰富的通用内置动作**：
  - **Mihomo / Clash API 无缝切换**：毫秒级切换 `rule`（规则分流）/ `direct`（全部直连）/ `global`（全局代理），不断网不重启（支持自定义 API 地址与 Secret）。
  - **代理服务启停**：自动识别已安装的 `Nikki`、`HomeProxy`、`OpenClash`、`PassWall 2`、`PassWall`、`Mihomo` 并执行启停。
  - **Wi-Fi 控制**：一键开关全部无线或仅开关 5G 无线。
  - **Tailscale 控制**：一键 `tailscale up` / `tailscale down`。
  - **CPU 性能调频**：一键切换 `performance`（高负载/VR 串流低抖动）与 `schedutil`（日常节能）。
- **可命名多条自定义脚本**：支持在页面中自由添加、编辑、排序多条带名称的 Shell 脚本，保存后直接出现在开关动作下拉菜单中供随时绑定。
- **指示灯反馈**：自动检测或手动指定机身 LED，拨动时亮灯 1 秒确认触发。
- **开机状态同步（可选）**：支持开机后自动按当前物理开关位置同步执行一次对应动作。
- **零编译依赖**：纯 Shell + 原生 LuCI JS（`PKGARCH:=all`），兼容 OpenWrt 24.10 / 25.12 / SNAPSHOT 及 ImmortalWrt。

## 目录结构

```text
luci-app-tr3600-switch/
├── Makefile
└── files/
    ├── etc/
    │   ├── config/tr3600_switch
    │   ├── init.d/tr3600-switch
    │   └── rc.button/BTN_0
    ├── usr/
    │   ├── libexec/tr3600-switch-run
    │   └── share/
    │       ├── luci/menu.d/luci-app-tr3600-switch.json
    │       └── rpcd/acl.d/luci-app-tr3600-switch.json
    └── www/luci-static/resources/view/system/tr3600-switch.js
```

## 集成到 OpenWrt / ImmortalWrt 编译树

将本仓库放入 `package/luci-app-tr3600-switch`，在 `make menuconfig` 中勾选：

```text
LuCI -> 3. Applications -> luci-app-tr3600-switch
```

## 许可证

GPL-3.0-only
