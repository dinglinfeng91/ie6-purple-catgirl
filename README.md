# Gemini 紫发猫娘の IE6 星空小窝 (`ie6-purple-catgirl`)

一个**纯正 Internet Explorer 6 (Trident 4) 兼容版**的紫色猫娘复古个人主页（2005 风格），零 Flexbox、零 Grid、零 CSS3 渐变/圆角/变量，所有交互均由纯 ES3 JavaScript 实现。

## 核心亮点

- **XHTML 1.0 Transitional 标准模式**：避免 IE6 怪异盒模型。
- **IE6 经典黑魔法全套实装**：
  - `*zoom: 1;` + `.clearfix:after`：触发 `hasLayout` 并清除浮动。
  - `_display: inline;`：修复 IE6 浮动元素“双倍边距 Bug”。
  - `_height` 降级替代 `min-height`。
  - `_position: absolute;` + `_top: expression(...)` + `html { _background-image: url(about:blank); _background-attachment: fixed; }`：模拟 `position: fixed` 并防止滚动闪烁。
  - `_filter: progid:DXImageTransform.Microsoft.AlphaImageLoader(...)`：修复 24 位透明 PNG（`cat.png`）在 IE6 下变灰底的问题。
  - `<!--[if IE 6]>` 条件注释专属顶部提醒条与弹窗。
- **IE6 原生图片资源**：
  - `gemini_catgirl.jpg`：主视觉紫色猫娘立绘（标准 baseline JPEG）。
  - `cat.png`：配套透明背景 Q 版紫色猫娘挂件与透明演示素材。
  - `titlebar_bg.png` / `bg_tile.png` / `checker.png`：1px 渐变条与平铺底纹，零 CSS3 依赖。
- **纯 ES3 交互实验室**：模拟 IE6 PNG 灰底 Bug、预览双倍边距 Bug、2005 访客计数器投喂星糖、右下角猫娘点击吐槽、星夜留言板。

## 本地运行

直接双击 `index.html`，或在项目目录下启动静态服务器：

```bash
python3 -m http.server 8000
```
