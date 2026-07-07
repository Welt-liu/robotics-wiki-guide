# 视频标签维护

将原有的嵌入式视频播放器（`<div class="video-container">` + `<iframe>`）替换为美观醒目的跳转链接卡片，**不直接嵌入播放视频**。

## 检查项

- 识别所有 `<div class="video-container">` 包裹的 `<iframe>` 视频嵌入标签
- 从 `<iframe>` 的 `src` 中提取视频 ID（Bilibili 的 `bvid`、YouTube 的 `v` 参数）
- 替换为平台对应配色的醒目跳转卡片（大播放按钮 + 渐变背景 + CTA 按钮）

## 转换规则

### Bilibili 视频

提取 `bvid` 参数，生成 Bilibili 视频链接。

原始格式：

```html
<div class="video-container">
<iframe width="900" height="600" src="//player.bilibili.com/player.html?bvid=BV..." title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>
```

转换为（Bilibili 粉色调，宽幅醒目卡片）：

```html
<a href="https://www.bilibili.com/video/BV..." target="_blank" rel="noopener noreferrer" style={{"display": "flex", "alignItems": "center", "gap": "16px", "padding": "20px 24px", "background": "linear-gradient(135deg, rgba(251, 114, 153, 0.12), rgba(0, 161, 214, 0.06))", "border": "1px solid rgba(251, 114, 153, 0.2)", "borderRadius": "12px", "textDecoration": "none", "boxShadow": "0 2px 16px rgba(251, 114, 153, 0.08)"}}>
  <span style={{"display": "flex", "alignItems": "center", "justifyContent": "center", "minWidth": "52px", "height": "52px", "borderRadius": "50%", "background": "linear-gradient(135deg, #fb7299, #e8516e)", "color": "#fff", "fontSize": "24px", "flexShrink": "0", "boxShadow": "0 3px 12px rgba(251, 114, 153, 0.35)"}}>▶</span>
  <div style={{"flex": "1", "minWidth": "0"}}>
    <div style={{"fontSize": "16px", "fontWeight": "700", "color": "#d94a64", "marginBottom": "4px"}}>📺 Bilibili 视频教程</div>
    <div style={{"fontSize": "12px", "color": "#6b7280", "lineHeight": "1.5"}}>BV... · 点击跳转 Bilibili 观看</div>
  </div>
  <span style={{"display": "inline-flex", "alignItems": "center", "gap": "4px", "padding": "8px 18px", "background": "linear-gradient(135deg, #fb7299, #e8516e)", "color": "#fff", "fontSize": "13px", "fontWeight": "700", "borderRadius": "20px", "flexShrink": "0", "whiteSpace": "nowrap", "boxShadow": "0 2px 8px rgba(251, 114, 153, 0.3)"}}>观看视频 ↗</span>
</a>
```

### YouTube 视频

提取视频 ID，生成 YouTube 视频链接。

原始格式：

```html
<div class="video-container">
<iframe width="900" height="600" src="https://www.youtube.com/embed/VIDEO_ID" ...></iframe>
</div>
```

转换为（YouTube 红色调，宽幅醒目卡片）：

```html
<a href="https://www.youtube.com/watch?v=VIDEO_ID" target="_blank" rel="noopener noreferrer" style={{"display": "flex", "alignItems": "center", "gap": "16px", "padding": "20px 24px", "background": "linear-gradient(135deg, rgba(255, 0, 0, 0.1), rgba(204, 0, 0, 0.04))", "border": "1px solid rgba(255, 0, 0, 0.2)", "borderRadius": "12px", "textDecoration": "none", "boxShadow": "0 2px 16px rgba(255, 0, 0, 0.08)"}}>
  <span style={{"display": "flex", "alignItems": "center", "justifyContent": "center", "minWidth": "52px", "height": "52px", "borderRadius": "50%", "background": "linear-gradient(135deg, #ff0000, #cc0000)", "color": "#fff", "fontSize": "24px", "flexShrink": "0", "boxShadow": "0 3px 12px rgba(255, 0, 0, 0.35)"}}>▶</span>
  <div style={{"flex": "1", "minWidth": "0"}}>
    <div style={{"fontSize": "16px", "fontWeight": "700", "color": "#cc0000", "marginBottom": "4px"}}>▶️ YouTube 视频教程</div>
    <div style={{"fontSize": "12px", "color": "#6b7280", "lineHeight": "1.5"}}>VIDEO_ID · 点击跳转 YouTube 观看</div>
  </div>
  <span style={{"display": "inline-flex", "alignItems": "center", "gap": "4px", "padding": "8px 18px", "background": "linear-gradient(135deg, #ff0000, #cc0000)", "color": "#fff", "fontSize": "13px", "fontWeight": "700", "borderRadius": "20px", "flexShrink": "0", "whiteSpace": "nowrap", "boxShadow": "0 2px 8px rgba(255, 0, 0, 0.3)"}}>观看视频 ↗</span>
</a>
```

## 设计要点

| 元素 | 规格 | 说明 |
|------|------|------|
| 卡片内边距 | `20px 24px` | 宽幅卡片，视觉醒目 |
| 播放按钮 | 52×52px 圆形 | 渐变填充 + 投影，品牌色 |
| 标题 | 16px / 700 | 品牌深色，醒目 |
| CTA 按钮 | 圆角胶囊形 | 白字渐变底 + 投影，引导点击 |
| 卡片阴影 | `boxShadow` | 品牌色微光，增加层次感 |
| 背景 | 135deg 渐变 | 品牌色双色渐变，半透明 |

## 注意事项

- 保持 `target="_blank"` 和 `rel="noopener noreferrer"` 在新标签页打开
- 平台对应配色：Bilibili 粉 `#fb7299`、YouTube 红 `#ff0000`
- 卡片整体可点击，CTA 按钮用于视觉引导
- 替换后删除原有的 `<div class="video-container">` 包裹
