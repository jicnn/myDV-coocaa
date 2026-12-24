<div align="center">
    <h1>myDV · 酷开 / 创维低端机优化版</h1>
    <p>基于 <a href="https://github.com/mytv-android/myDV">mytv-android/myDV</a> 2.5.64，针对 1GB RAM 酷开 / 创维 Android TV 的低内存定制分支</p>
    <img src="https://img.shields.io/badge/Android-6.0%2B-informational?logo=android" alt="Android 6.0+"/>
    <img src="https://img.shields.io/badge/ABI-armeabi--v7a-orange" alt="armeabi-v7a"/>
    <img src="https://img.shields.io/badge/base-2.5.64-blue" alt="base 2.5.64"/>
    <img src="https://img.shields.io/badge/RAM-1GB%20optimized-green" alt="1GB optimized"/>
</div>

> 上游原版请在 [Releases](https://github.com/jicnn/myDV-coocaa/Releases) 下载；本分支只改内存行为与更新源，功能与界面与上游一致。

## 为什么需要这个版本

上游 `2.5.64` 在我们的酷开 / 创维 1GB 内存电视上出现「一打开就闪退回桌面」，实测结论如下：

| 项目 | 实测结果 |
|---|---|
| 设备 | 创维 / 酷开 `1AA81_P3H`（`T963` / `t5fl`），Android 9，32 位 `armv7l`，**1GB RAM**，UI 1280×720，4K 面板视频直通 |
| 现象 | 启动后约 3~9 秒被踢回桌面；无 Java 崩溃栈、无 tombstone、无 DropBox 记录 |
| 退出方式 | `Zygote: Process ... exited due to signal (9)` → `ActivityManager: Process com.github.mytv.dv has died: fore TOP` |
| 内核证据 | `lowmemorykiller: Killing '.github.mytv.dv', adj 0, to free 679880kB / 705392kB ... Foreground task killed` |
| 内存曲线 | RSS 3 秒内由 ~50MB 冲到 **683MB**（清空 187MB 缓存后仍达 **645MB**），MemAvailable 跌至 8MB |
| 排除项 | 不是代码崩溃，也不是投屏服务 / 应用商店 / movieplatform 抢内存；已排除 `largeHeap`、调 `oom_score_adj`（本来就是 adj=0）等无效手段 |

相关排查记录与证据包见 [上游 Issues](https://github.com/mytv-android/myDV/issues)。

## 本分支做了哪些优化

在原 APK 基础上做 **两轮共 13 项 smali 级精确改动**（第一轮 6 项 + 第二轮 7 项），Manifest、资源、`assets/*.js`、`.so` 全部字节级保留，不开 `largeHeap`、不精简业务功能：

| # | 模块 | 改动 | 目的 |
|---|---|---|---|
| 1 | ExoPlayer 缓冲 | `setBufferDurationsMs` 起播 1000→500ms、重缓冲 2000→1000ms、最小缓冲 50000→30000ms | 降低首屏播放预分配 |
| 2 | 视频预缓存 | `video-start-prefetch`（首屏 2MB `CacheWriter`）直接返回 | 取消首屏静默期的额外内存分配 |
| 3 | 缓存上限 | 默认 `cache_limit` 128MB→64MB（指向已有 `MB_64` 枚举，设置里仍可手动选 128MB 及以上） | 降低磁盘缓存与 `video-media` SimpleCache 水位 |
| 4 | Coil3 图片内存 | 显式 `MemoryCache.Builder.maxSizeBytes(12MB)` | 原默认按 `memoryClass` 约 29~38MB，压到 12MB，抑制首页卡片/封面并发解码峰值 |
| 5 | 更新检查 API | `api.github.com/repos/mytv-android/myDV/releases/latest` → `api.github.com/repos/jicnn/myDV-coocaa/releases/latest` | 跟随本分支 Release 更新 |
| 6 | 项目地址入口 | 关于页 / 项目地址 → `https://github.com/jicnn/myDV-coocaa/Releases` | 指向本分支发布页 |

> 说明：第一轮只覆盖了启动与播放链路，实测点击首页「推荐」刷新时仍会冲到约 490MB 并被 LMK 杀掉，因此追加了第二轮首页刷新专项优化。

### 第二轮：首页推荐刷新专项（2026-12-24）

| # | 模块 | 改动 | 目的 |
|---|---|---|---|
| 7 | 图片解码并发 | Coil3 `BitmapFactoryDecoder` 并行度 4→2 | 降低多张大图同时解码的瞬时峰值 |
| 8 | 图片解码格式 | JPEG 强制 RGB_565（跳过 `allowRgb565` 判断） | 每像素 4B→2B，封面解码内存减半 |
| 9 | 图片解码尺寸 | `ImageLoader.Builder.maxBitmapSize(512, 512)` | 限制首页大图解码后的 bitmap 尺寸 |
| 10 | 图片内存缓存 | `maxSizeBytes` 12MB→8MB | 进一步压缩常驻缓存 |
| 11 | 网络并发 | 图片 Client 与 API Client 两处 OkHttp `Dispatcher`：总并发 6、单主机 2 | 控制刷新时接口与封面的并发请求数 |
| 12 | 首页推荐条数 | `j76` 首页 feed 单页条数上限 8（offset 同步按钳制后的值） | 减少一次性返回的 JSON/对象树与卡片数量 |
| 13 | QuickJS | `QuickJSContext.create()` 后 `setMemoryLimit(64MB)`、`setMaxStackSize(512KB)` | 给脚本运行时设硬上限，避免解析异常数据时无界增长 |

实测（1GB 创维电视）：首屏 RSS ~160MB / PSS 72MB；两次点抽屉「推荐」刷新峰值 RSS 约 465–495MB，1–6 秒回落至 80–120MB，未再闪退；期间 LMK 仅回收低优先级后台 `id.ext.services`、`id.defcontainer`，myDV 前台存活。功能取舍：首页单次推荐条数约减半、封面图默认 RGB_565（肉眼基本无差，个别渐变图可能略有色带）。

> 说明：第二轮补丁已并入同一个 Release 资产 `myDV-2.5.64-coocaa-lowmem.apk`，版本号保持 `2.5.64`（versionCode 64），未新增版本；后续修订继续覆盖同一资产。

## 下载与安装

1. 从 [Releases](https://github.com/jicnn/myDV-coocaa/Releases) 下载 `armeabi-v7a` APK（约 13.8MB）。
2. **本分支使用独立签名（`lite.keystore`），与上游官方签名不同，无法直接覆盖安装官方版**。需先卸载原版再安装：
   ```bash
   adb connect <电视IP>:5555
   adb -s <电视IP>:5555 uninstall com.github.mytv.dv
   adb -s <电视IP>:5555 install -r myDV-coocaa.apk
   ```
   卸载会清除登录态与设置，安装后需重新填写 Cookie。
3. 后续升级本分支时，直接覆盖安装即可（前提是 Release 里的 APK 保持同一签名）。
4. 需要回退上游原版时，同样先卸载本分支，再装官方 APK。

### Cookie 填写

如需登录，在设置中填写 Cookie：登录网页端 <https://www.douyin.com>，用 Chrome 插件（如 [Cookie Editor](https://chromewebstore.google.com/detail/cookie-editor/hlkenndednhfkekhgcdicdfddnkalmdm)）导出 **Header String** 格式的完整 Cookie 后粘贴。不要在控制台用 `document.cookie` 获取，会漏掉敏感字段。也可使用本仓库的 [myDV-cookie-pusher-v1.0.zip](./myDV-cookie-pusher-v1.0.zip) 浏览器插件一键推送到电视。

更多填写帮助见上游 [issue #25](https://github.com/mytv-android/myDV/issues/25)。

### 操作方式

- 上下左右键移动焦点，返回键打开导航栏
- 视频页左键 / 屏幕左侧显示推荐面板，右键 / 屏幕右侧显示进度条，继续按左右键快进快退
- 确认键 / 点击中间暂停或播放
- 连续按两次返回键退出应用

## 验证是否再被 LMK 杀掉

安装后冷启动，采样 20 秒内存与内核日志：

```bash
adb -s <电视IP>:5555 shell "logcat -c; am start -n com.github.mytv.dv/.MainActivity"
for i in $(seq 1 20); do
  adb -s <电视IP>:5555 shell "ps -A -o RSS,NAME | grep -i mytv | head -1; grep MemAvailable /proc/meminfo"
  sleep 0.6
done
adb -s <电视IP>:5555 shell "dmesg | grep -A3 'lowmemorykiller: Killing' | tail -12"
```

对照原版：峰值 683MB / 645MB 且必现 `Foreground task killed`。**峰值明显低于原版且无 `lowmemorykiller: Killing` 即为改善**。若仍被杀，请附带上述采样与脱敏后的 `dmesg` 提 issue（注意：创维系统 SDK 会在 logcat 中打印账号手机号与 token，提交前务必脱敏，不要上传完整 logcat）。

## 已知限制

- 仅面向 **1GB 内存、32 位 ARM** 的低端电视优化；内存充裕的设备请用上游原版。
- 应用内自动更新指向本仓库 Releases，Release 的 tag 需高于当前版本（如 `V2.5.65`），且 APK 必须用同一把 `lite.keystore` 重签，否则系统拒绝覆盖安装。
- 同版本（`V2.5.64`）修订只覆盖同一 Release 资产、不提升 tag，应用内更新检查不会提示，需要手动下载覆盖安装。
- 上游每隔几天更新；本分支以「跟随主要功能、延长单版本适用时间」为原则，不逐版同步纯 UI 改动。

## 致谢与许可

基于 [mytv-android/myDV](https://github.com/mytv-android/myDV) 修改，遵循上游原有的开源许可证（见 [LICENSE](./LICENSE)）。感谢上游作者与社区。
