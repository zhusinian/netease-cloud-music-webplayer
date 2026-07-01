## Netease Cloud Music Webplayer

这是一个独立维护的 Electron 项目，用来封装网易云音乐网页版。

## 当前行为

- 点击窗口关闭按钮时，不直接退出应用
- 关闭按钮行为是最小化到托盘
- 真正退出应用请使用托盘菜单里的 `Quit`

这套行为来自 `nativefier.json` 中的 `tray: true` 和主进程关闭事件逻辑。

## 运行环境

- Node.js 18+ 或 20+
- npm 9+
- Linux x64

## 从零开始开发运行

先获取项目代码并进入项目目录：

```bash
git clone <your-repo-url>
cd netease-cloud-music-webplayer
```

安装依赖：

```bash
npm install
```

启动应用：

```bash
npm start
```

开发运行也可以使用：

```bash
npm run dev
```

入口文件：

- `lib/main.js`

目标网页：

- `https://music.163.com/st/webplayer`

## 从零开始打包

首次打包前先安装依赖：

```bash
npm install
```

生成未安装目录包：

```bash
npm run pack:dir
```

生成 Debian 安装包：

```bash
npm run dist:deb
```

默认输出目录：

- `dist/`

主要产物：

- `*.deb`

## 安装

打包完成后，在 `dist/` 目录下会得到 `.deb` 文件。

使用系统包管理器安装：

```bash
sudo dpkg -i dist/*.deb
```

如果安装时提示依赖问题，再执行：

```bash
sudo apt-get install -f
```

安装完成后，可以从应用菜单启动，也可以在终端运行：

```bash
netease-cloud-music-webplayer
```

## 维护建议

- 先在本项目里改
- 先本地运行验证
- 验证通过后再打 `deb` 包安装
