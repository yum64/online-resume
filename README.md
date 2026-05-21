# 在线简历

这是一个静态在线简历页面，可以直接发布到 GitHub Pages、Netlify 或 Vercel。

## 文件说明

- `index.html`：页面内容
- `styles.css`：页面样式
- `assets/resume-hero.png`：首页背景图

## GitHub Pages 发布步骤

1. 登录 GitHub，创建一个新仓库，例如 `online-resume`
2. 上传本文件夹中的全部文件和 `assets` 文件夹
3. 进入仓库的 `Settings`
4. 打开 `Pages`
5. `Source` 选择 `Deploy from a branch`
6. `Branch` 选择 `main`，目录选择 `/root`
7. 保存后等待 1-2 分钟

发布完成后，访问地址通常是：

```text
https://你的用户名.github.io/online-resume/
```

## 后续修改

修改 `index.html` 里的姓名、经历、项目和联系方式后，重新提交到 GitHub，线上页面会自动更新。
