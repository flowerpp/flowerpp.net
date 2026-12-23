---
title: "版本号从 1.0.0 开始，iOS 编辑体验改进"
date: 2026-12-10
summary: "小纸条各端的正式版本号统一从 1.0.0 开始。iOS 版键盘工具栏对齐设计稿，编辑页菜单里也能同步，同步后接着写不再误报保存失败。"
draft: false
items:
  - id: version-1-0
    category: 改进
    summary: "正式版本号从 1.0.0 开始"
    detail: |
      小纸条 Android 版、Mac 版统一采用「主版本.次版本.修订号」的版本号，从 1.0.0 开始。下载区显示的就是最新的正式版本。
  - id: ios-keyboard-panel
    category: 改进
    summary: "iOS 版键盘工具栏重新排版"
    detail: |
      键盘上方的按钮收进一整块面板里，并按屏幕宽度自动适配，小屏手机上也能显示全。
  - id: ios-editor-sync
    category: 新功能
    summary: "iOS 版编辑页也能同步"
    detail: |
      编辑笔记时，右上角「⋯」菜单里可以直接同步 Git 空间，不用退回首页。
  - id: stability
    category: 修复
    summary: "同步后接着写不再误报「保存失败」"
    detail: |
      iOS 版自动同步拉下新内容后，接着编辑这篇笔记时，不会再提示「这篇笔记在别处被修改过」。
---
