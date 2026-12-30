# 第 1 章示例代码

配套教材：《前端基础教学-第1章-前端开发全景与环境搭建》
用途：课堂演示与学员跟练，保证「环境零阻塞」。

## 文件清单

| 文件 | 对应教材位置 | 说明 |
|---|---|---|
| `index.html` | 1.2.3 手写第一个 HTML 页面 | 完整骨架，可直接运行；含 charset、viewport、标题、段落、列表、链接 |
| `about.html` | 1.2.4 练一练：自我介绍页面 | 学员练习参考成品，含 h1、p、3 项兴趣列表与外链 |

## 怎么打开

1. 方式一：在文件管理器中双击 `index.html`，用 Chrome 打开。
2. 方式二（推荐）：用 VS Code 打开本文件夹 → 安装 Live Server 插件 → 右键 `index.html` →「Open with Live Server」，之后每次 Ctrl+S 保存浏览器自动刷新。

## 必做的 30 秒实验（charset 与乱码）

1. 在 VS Code 中打开 `index.html`，删掉 `<meta charset="UTF-8">` 这一行，按 Ctrl+S 保存。
2. 观察浏览器：中文变成乱码（如「浣犲ソ锛屽墠绔锛紒」）。
3. 把这一行补回来保存，中文立即恢复正常。
4. 结论：中文乱码先查 charset；文件本身也必须按 UTF-8 保存（VS Code 右下角可查看与切换编码）。

## 上机命令速查

```bash
cd Desktop          # 进入桌面
mkdir my-web        # 新建文件夹
cd my-web           # 进入文件夹
ls                  # 查看内容（Windows cmd 用 dir）
rm 文件名            # 删除文件（不可恢复，慎用）
```

## 首次推送 GitHub

```bash
git init
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
git add .
git commit -m "完成第一个 HTML 页面"
git remote add origin https://github.com/你的用户名/my-web.git
git branch -M main
git push -u origin main
```

日常节奏：改代码 → `git add .` → `git commit -m "说明"` → `git push`。
不确定当前状态时先敲 `git status`。
