# GitHub 新手笔记

## 三个概念
- **仓库（Repository）**：云端文件夹，存放项目文件
- **提交（Commit）**：保存一次改动快照，可随时回退
- **推送（Push）**：把本地提交上传到 GitHub

## 日常上传三步
```bash
git add .
git commit -m "本次改了什么"
git push
```

## 下载别人的仓库
```bash
git clone https://github.com/用户名/仓库名.git
```

## 账号安全
- 已开启两步验证（2FA），登录 = 密码 + 验证器 App 的 6 位动态码
- **恢复码务必离线保存**：手机丢失时唯一自救方式
- 命令行推送需用 Personal Access Token，不能直接用登录密码

## 本仓库文件
- `index.html`：可直接预览的示例网页
- `hello.py`：最简单的 Python 小程序
- `notes.md`：本笔记
