---
title: "小纸条 iOS 版首版，Mac 版新建日记"
date: 2026-11-29
summary: "小纸条有了 iPhone 版：本地写笔记、通过 Git 与 Mac / Android 互通，还带搜索、阅读视图、键盘工具栏和两套外观主题。Mac 版可以一键新建日记、月记、年记；修改 Git 空间时会先验证连接。"
draft: false
items:
  - id: ios-first
    category: 新功能
    summary: "小纸条 iOS 版首版"
    image: ios-editor.png
    detail: |
      iPhone 上也能用小纸条了：

      - 登录账号后，在本地新建、编辑、删除笔记，编辑时实时渲染 Markdown
      - 通过 Git 与 Mac 版、Android 版互通，同一个仓库三端都能读写
      - 首页按「最近 / 最爱 / 主目录 / 标签」组织，可按文件名、编辑时间、创建时间排序
      - 按标题和正文搜索当前工作空间的笔记

      iOS 版目前还在测试，暂不提供下载。
  - id: ios-reading
    category: 新功能
    summary: "iOS 版阅读视图、源码模式，回到上次的位置"
    detail: |
      笔记右上角「⋯」可以切换阅读视图和源码模式。再次打开笔记时，会回到上次阅读和编辑的位置；保存失败时会明确提示，不会悄悄丢内容。
  - id: ios-theme
    category: 新功能
    summary: "iOS 版外观主题：暖黄 / 天蓝"
    images: [ios-home.png, ios-home-sky.png]
    detail: |
      设置里可以在暖黄和天蓝两套主题之间切换。界面文案也做了统一：「回收站」改叫「废纸篓」，「新建备忘录」改叫「新建笔记」。
  - id: ios-keyboard
    category: 新功能
    summary: "iOS 版键盘工具栏，支持插入图片"
    image: ios-keyboard.png
    detail: |
      编辑时键盘上方有一条工具栏：撤销、重做、插入标题、插入日期、插入图片、收起键盘。插入图片可以从相册或相机选择，能选择是否保留原图，勾选时会显示图片大小。
  - id: ios-find
    category: 新功能
    summary: "iOS 版在文稿中查找"
    image: ios-find.png
    detail: |
      笔记「⋯」→「在文稿中查找」，底部出现查找栏：所有命中都会高亮，当前命中颜色更深，显示「第几个 / 共几个」，可以上一个、下一个跳转。
  - id: ios-journal
    category: 新功能
    summary: "iOS 版新建日记 / 月记 / 年记，废纸篓补全"
    detail: |
      - 主目录「⋯」可以新建日记、月记、年记，标题自动生成；选中某个文件夹时就建在这个文件夹里
      - 废纸篓可以查看已删笔记的内容、一键清空，过期的笔记会按保留天数自动清理
  - id: desktop-journal
    category: 新功能
    summary: "Mac 版新建日记 / 月记 / 年记"
    detail: |
      左栏「我的文档」旁边的「⋯」菜单里，「新建笔记」后面新增了「新建日记」「新建月记」「新建年记」，标题自动生成，例如「2026-07-09 周四 第28周」「2026-07」「2026」。
  - id: git-space
    category: 改进
    summary: "修改 Git 空间时先验证连接，报错更清楚"
    detail: |
      Mac 版和 Android 版：

      - 修改 Git 空间后点保存，会先验证连接，失败时提示原因并且不保存；Android 版还会检查分支是否存在
      - 测试连接时会列出远程仓库有哪些分支；克隆和同步失败时，提示里会带上具体原因
      - 填错账号信息时，测试连接会如实报错，不会再误报「连接成功」
  - id: stability
    category: 修复
    summary: "若干问题修复"
    detail: |
      修复了 Git 报错有时被归错类型的问题（例如把「仓库不存在」误报成「认证失败」）。
---
