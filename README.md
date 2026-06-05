# Historical Timeline Report Skill

一个用于生成历史人物生平时间线 HTML 报告的 Codex Skill，并附带王安石报告示例。

## 内容

- `skill/build-historical-timeline-report/`  
  Codex Skill 本体。它沉淀了来源核验、年龄年表、时代背景、地点映射、互动地图、HTML 交付和浏览器验收流程。

- `examples/wang-anshi/`  
  王安石生平时间线 HTML 示例，包含中文北宋 SVG 地图底图、地点与时间线双向高亮、地图缩放、滚轮缩放和拖拽平移。

## 安装 Skill

把 skill 目录复制到 Codex skills 目录：

```bash
cp -R skill/build-historical-timeline-report ~/.codex/skills/
```

之后可以这样使用：

```text
Use $build-historical-timeline-report 给我做一个苏轼的生平时间线 HTML 报告
```

## 查看示例

直接打开：

```text
examples/wang-anshi/wang-anshi-timeline.html
```

如果浏览器对本地资源有限制，可以在仓库根目录启动临时服务：

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

然后访问：

```text
http://127.0.0.1:8765/examples/wang-anshi/wang-anshi-timeline.html
```

## 设计原则

- 先查证来源，再生成叙事。
- 年龄、背景、事件、地点和争议要同时呈现。
- 地图优先使用授权清楚的历史 SVG 底图。
- 时间线地点和地图点需要双向联动。
- HTML 报告交付前必须做静态检查和浏览器验收。

## 授权

本仓库中原创的 Skill 文本、示例 HTML、CSS 和 JavaScript 采用 MIT License。第三方素材和生成图片说明见 `THIRD_PARTY_NOTICES.md`。
