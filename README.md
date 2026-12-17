# VHAqq

Jetpack Compose UI replacement for QQ (`com.tencent.mobileqq`, NT architecture).

**原作者与来源声明**

- 原项目：ModernQQ，作者 **HaperWu** — https://github.com/HaperWu/ModernQQ
- 上游原项目：Material3 TIM，作者 **linx3141** — https://github.com/linx3141/Material3Tim
- 本修改版（VHAqq，包名 `io.github.vahuaer.vahqq`）由 **VAHua** 基于 HaperWu/ModernQQ 修改 — https://github.com/VAHua/VHAqq
- 许可证：GPL-3.0

当前版本：0.9.10（versionCode 26）。

主要修复与修改：
- 修复模块自建通知与 QQ/HMS 推送重复、通知图标异常（统一交给 QQ 原生推送）
- 相册选图可调用 QQ 自带图片编辑器；相机临时照片/视频自动删除
- 聊天图片/视频查看器支持完整历史媒体左右滑动与九宫格列表（含视频，视频可点击播放）；超长图放大清晰度优化
- 语音改为应用内录音 + QQ 风格语音输入栏（麦克风按钮切换「按住 说话」，松开发送，取消丢弃）
- 按住说话浮层改为 QQ 同款：顶部动态波形气泡 + 底部「取消 / 滑到这里 转文字 / 松开 发送」，按下/跨区/松手带震动反馈；滑到「转文字」调用 QQ 内核 `translatePtt2Text` 转文字发送并撤回原语音（失败保留语音）
- 直接点击聊天视频改为进入图片/视频混合查看器并定位到该视频页，可左右滑动切换相邻图片/视频
- 修复系统返回退出 QQ 与返回过渡动画；移除「进入原生 QQ 页面」入口
- 修复入群 JSON 灰条显示「[系统消息]」与 QQ 邮箱提醒卡片打不开
- 重绘应用图标：紫蓝渐变 + 白色聊天气泡 + VH 字母
- 修复仅含灰条/系统通知的会话在外层列表显示「[无消息]」：后台取最新消息摘要兜底刷新
- 取消示例页面预览功能；关于页补充原作者/上游/本仓库声明