# 冰面炫舞（Ice Dance）

一款竖屏休闲竞速小游戏，已封装为 **Android App**（基于 Capacitor）。游戏本身使用 HTML5 Canvas 实现，打包后为原生可安装的 APK。

## 玩法
- 4 列通道，每一行随机有 1~2 片「草坪」，其余是「水池」。
- 点击下一行的草坪前进；点到水池会落水，1 秒后回到原草坪。
- 与 3 个人机对手同赛道竞速；第一个完成后进入 10 秒倒计时，倒计时结束结算。
- 完成者按用时排名，未完成者按进度排名。

## 特色
- 宠物选择：小猫 / 小狗 / 九尾狐（Q 版动漫风，背对玩家的俯视趴姿，带待机与跳跃动画）。
- 人机难度：新手 / 普通 / 高手 / 大师。
- 准备环节：3、2、1 倒数。
- 5 首原创洗脑 BGM（Web Audio 实时合成），比赛开始随机挑选一首。
- 设置：音效 / 背景音乐 / 震动 / 落水惩罚。

## 工程结构
```
ice-dance/
├── www/                        # 游戏网页资源（HTML / CSS / JS）
│   ├── index.html
│   ├── css/style.css
│   └── js/{utils,config,pets,bgm,game}.js
├── android/                    # Capacitor 生成的 Android 原生工程
├── .github/workflows/          # GitHub Actions：自动打包 APK
├── capacitor.config.json       # App 名称 / 包名 / webDir
├── package.json
└── README.md
```

## 本地浏览器预览
直接用浏览器打开 `www/index.html` 即可。

## 构建 Android App

### 方式一：GitHub Actions 自动打包（推荐，无需本地 Android SDK）
1. 把本工程推送到 GitHub 仓库；
2. 打开仓库的 **Actions** 页面，选择 **Build Android APK**，点击 **Run workflow**；
3. 构建完成后，在该次运行页面底部下载 **Artifacts → ice-dance-debug-apk**；
4. 解压得到 `app-debug.apk`，传到 Android 手机安装（需允许「安装未知来源应用」）。

> 推送到 `main` 或 `master` 分支时会自动触发构建。

### 方式二：Android Studio 本地构建
1. 安装 [Android Studio](https://developer.android.com/studio)（自带 JDK 与 Android SDK）；
2. 在工程根目录执行：
   ```bash
   npm install
   npx cap sync android
   ```
3. 用 Android Studio 打开 `android/` 目录；
4. 点击 Run 运行到手机/模拟器，或 **Build → Build Bundle(s) / APK(s) → Build APK(s)**。

### 修改应用信息
- App 名称、包名：`capacitor.config.json`（修改后执行 `npx cap sync android`）
- 应用图标 / 启动图：`android/app/src/main/res/`
- 游戏参数：`www/js/config.js`

## 操作
- 主页：开始游戏 / 宠物 / 设置
- 游戏内：点击草坪前进；右上角 🏠 返回主页

## 版权说明
《鸡你太美》曲目为同名原创鬼畜风格旋律，非原曲旋律复制；其余曲目均为原创。