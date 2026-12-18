---
title: "GitHub 每日开源精选 · 2026-12-17｜传原图、救小图、压视频，三个工具不用先传网盘"
published: 2026-12-17
draft: false
description: "LocalSend 局域网传原图、HandBrake 试压录屏、Upscayl 放大低分辨率插画。"
tags: [GitHub, 开源, 媒体工具, 局域网]
category: 技术分享
lang: zh-CN
author: Cyber先锋社
series: GitHub每日精选
seriesOrder: 49
githubRepos:
  - {name: localsend/localsend, id: 578822531}
  - {name: HandBrake/HandBrake, id: 41215835}
  - {name: upscayl/upscayl, id: 519577891}
---

手机录完屏，下一步常常才开始麻烦：原视频太大，封面图只有几百像素，电脑偏偏不是同一个牌子。今天这三个开源项目，不用全装。你卡在哪一步，就看哪一段。

## 01｜LocalSend：手机拍的原图，直接发到电脑

手边是 iPhone 和 Windows，AirDrop 用不了。要传一整组照片，也不想先发到聊天窗口再一张张存，这时可以试试 LocalSend。

![两台设备，同一个局域网：手机选原图、接收端确认、电脑收到原文件](./images/github-daily-2026-12-17/01.svg)

*原创操作示意，非软件实测截图。*

两台设备都打开应用，连到能互相访问的局域网。发送端选文件、点对方设备，接收端确认。录屏、PDF、照片都可以按文件发，不需要先把它们传到网盘。

同一个 Wi-Fi 却互相看不见？先换到自己的热点试一次。宿舍、会议室的访客网络可能会把设备彼此隔开，反复重开应用也解决不了。

项目：[localsend/localsend](https://github.com/localsend/localsend)

## 02｜HandBrake：先试压 20 秒，别把整段重来三遍

演示录屏要交给老师，原文件大得传不动。与其一上来把清晰度拉到最低，不如挑一段有字号最小的界面文字的片段，先看压完还读不读得清。

![先试压一段，再交整片：选小字密集片段、预览 20 秒、核对小字和声音](./images/github-daily-2026-12-17/02.svg)

*原创操作示意，非软件实测截图。*

先从通用预设里的 1080p 开始；给不同设备播放，优先试 MP4 和 H.264。用预览跑一小段，看看输入框小字、亮色背景上的灰字，以及鼠标快速划过时的画面。这几处都清楚，再跑全片。

预览是为了判断画面，不是精确预测最终大小。上传有硬上限时，转完核一下成品体积和声音再提交，原片先留着。

项目：[HandBrake/HandBrake](https://github.com/HandBrake/HandBrake)

## 03｜Upscayl：只有一张小图，放大之前先看看左右对比

最适合拿它试的不是一张糊掉的截图，而是一张本来就小、轮廓却还看得清的插画。比如原图只有 320px 宽，做活动封面时一拉大，边缘全是锯齿。

![小图放大，先看边缘：原图 320 px、输出放大、左右比对轮廓](./images/github-daily-2026-12-17/03.svg)

*原创操作示意，非软件实测截图。*

导入原图，先用默认模型出一张，重点对照眼睛、发丝或轮廓边缘。它可以补出看起来更顺的纹理，但补出来的不等于原来就有。图上有小字、二维码或证件信息，别用放大结果反推内容；找原图更靠谱。

桌面版需要兼容 Vulkan 的图形环境。第一次运行就报显卡相关错误，先查项目的设备要求，不用挨个换模型赌运气。

项目：[upscayl/upscayl](https://github.com/upscayl/upscayl)
