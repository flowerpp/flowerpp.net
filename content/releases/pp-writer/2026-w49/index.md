---
title: "导出与共享、首页一键同步"
date: 2026-12-05
summary: "笔记可以导出成 Markdown、PDF、长图、HTML 和纯文本；首页可以直接同步 Git 空间，并显示上次同步的时间。iOS 版补上了移动、重命名、笔记信息等常用操作。"
draft: false
items:
  - id: export-note
    category: 新功能
    summary: "导出笔记（iOS 版、Mac 版）"
    image: ios-export.png
    detail: |
      笔记「⋯」→「导出」，可以导出为 Markdown、PDF、长图（PNG）、HTML 或纯文本，并选择是否包含图片附件。文件保存到你选择的位置，原笔记不受影响，也不会上传到任何地方。
  - id: home-git-sync
    category: 新功能
    summary: "首页一键同步 Git 空间（iOS 版、Mac 版）"
    image: ios-sync-done.png
    detail: |
      Git 工作空间的首页可以直接同步：

      - iOS 版下拉或点同步按钮，Mac 版点笔记列表顶部的同步按钮
      - 同步中按钮转动，完成后提示拉取和推送了几篇；失败或有冲突时给出说明
      - 工作空间名称下的小字显示同步状态和时间，例如「已同步 · 10:32」；iPhone 编辑页也会显示
  - id: ios-share
    category: 新功能
    summary: "iOS 版共享笔记"
    detail: |
      笔记「⋯」→「共享」，通过系统共享面板发给其他 App，只走本机，不经过服务器。
  - id: ios-organize
    category: 新功能
    summary: "iOS 版移动、重命名笔记和文件夹"
    detail: |
      - 长按笔记或在菜单里选择「移动」，把笔记放到别的文件夹
      - 笔记和文件夹都可以手动重命名
      - 设置里新增「标题同步文件名」，改了标题文件名跟着改
  - id: ios-note-info
    category: 新功能
    summary: "iOS 版笔记信息、长按删除图片"
    image: ios-note-info.png
    detail: |
      - 编辑页右上角的「ⓘ」可以查看字数、段落、阅读时间、创建和编辑日期，还有目录
      - 长按笔记里的图片可以删除，图片会进废纸篓，撤销时图片和引用一起回来
      - 键盘工具栏可以一下跳到笔记顶端或底端
  - id: local-state
    category: 改进
    summary: "各设备各自记住自己的状态，「最爱」三端互通"
    detail: |
      最近打开、阅读位置这类本机状态不再通过 Git 同步，每台设备各自记住，不会互相覆盖。Mac 上收藏的笔记，在 Android 版的「最爱」里也能看到了。
  - id: ios-logo
    category: 改进
    summary: "iOS 版启动页 Logo 动画"
    detail: |
      启动页和关于页里，小飞机会在图标里飘一圈再回到原位，只播一次；系统开了「减少动态效果」时不播放。
---
