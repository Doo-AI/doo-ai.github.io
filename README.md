# GitHub Pages 上线说明（Doo AI Atelier 2.0.0）

这个目录就是 `https://doo-ai.github.io/` 需要发布的静态站点内容。

## 发布步骤

1. 打开 `doo-ai/doo-ai.github.io` 仓库。
2. 把本目录内的所有文件复制到仓库根目录（保持 `assets/` 与 `en/` 结构）：
   - `index.html`
   - `en/index.html`
   - `privacy.html`
   - `support.html`
   - `styles.css`
   - `.nojekyll`
   - `assets/`（logo、icons、screenshots）
3. 提交并推送，等待 GitHub Pages 重新构建。
4. 打开以下地址确认：
   - 中文首页：https://doo-ai.github.io/
   - English：https://doo-ai.github.io/en/
   - 隐私政策：https://doo-ai.github.io/privacy.html
   - 支持：https://doo-ai.github.io/support.html

## 商店链接

`index.html` 的两处商店按钮已指向 Microsoft Store 搜索「Doo AI」：

```html
<a class="btn primary" href="https://apps.microsoft.com/search?query=Doo%20AI" target="_blank" rel="noopener">微软商店搜索 Doo AI</a>
```

拿到正式应用页链接后，可以把两处 `search?query=...` 替换为具体 `apps.microsoft.com/detail/...` 地址。

## 不要上传

- `../store/`（Partner Center 提交材料）
- `../packages/`（安装包）
- `../checks/`（校验记录）

## 注意

- 不要在这个仓库里放 API Key、用户数据、日志或安装包。
- 隐私政策和支持页的联系邮箱统一为 `doo-ai@foxmail.com`。
- 站点不使用 Jekyll，`.nojekyll` 必须保留。
