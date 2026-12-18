# jzys 的博客

使用 [Hexo](https://hexo.io/zh-cn/) 搭建的个人博客，主题为 [Butterfly](https://github.com/jerryc127/hexo-theme-butterfly)（Apache-2.0）。

- 线上地址：https://lrx6666.github.io/
- 部署方式：GitHub Actions（推送到 `main` 后自动构建、发布到 GitHub Pages）

## 本地使用

```powershell
cd C:\Users\liu\my-blog
hexo server        # 本地预览 http://localhost:4000
```

## 写文章并发布

```powershell
hexo new post "我的第一篇文章"
# 编辑 source/_posts/ 下生成的文件，然后：
git add -A
git commit -m "新增文章"
git push
```

推送后等待 1–2 分钟，GitHub Actions 会自动更新线上博客。

## 修改外观

- 站点设置：`_config.yml`
- 主题设置：`_config.butterfly.yml`（菜单、封面、头像、副标题、归档、侧边栏等）
- 图片资源：`source/img/`

## 图片来源

- 首页/文章封面来自 [Unsplash](https://unsplash.com/)，可免费使用
- 头像来自 GitHub 公开头像