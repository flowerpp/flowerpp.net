---
title: "iPhone 语音播报与 GPS 就绪判断改进"
date: 2026-12-04
summary: "iPhone 上锁屏、静音、戴耳机、放音乐时语音播报都能正常出声；倒计时中切走也照常开跑；「GPS 已就绪」判断更准，不再频繁误报信号弱。"
draft: false
items:
  - id: ios-voice
    category: 改进
    summary: "iPhone 语音播报更可靠"
    detail: |
      倒计时提示音、整公里 / 阶段 / 分段播报、目标达成提示，在锁屏、静音键打开、戴耳机、App 在后台时都能正常出声。正在放音乐时，播报会先把音乐调小，播完再恢复，不会把音乐停掉。
  - id: ios-countdown
    category: 修复
    summary: "倒计时中切走或锁屏，照样开跑"
    detail: |
      iPhone 上 3·2·1 倒计时还没结束就切到别的 App 或锁屏，倒计时会在后台照常走完、播放提示音，并正常开始跑步。
  - id: ios-gps-ready
    category: 改进
    summary: "「GPS 已就绪」判断更准"
    detail: |
      iPhone 跑前页不再刚定到第一个点就显示「已就绪」；就绪之后，室外精度小幅波动也不会马上掉成「信号弱」。
---
