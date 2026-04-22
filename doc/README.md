# pension-inequality-sim ドキュメント

## ディレクトリ構成

```text
pension-inequality-sim/
├── PROMPT.md
├── README.md
├── CONVERSATION.md
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── .gitignore
├── doc/
│   └── README.md
└── src/
    ├── index.html
    ├── summary.html
    ├── narration-script.json
    └── data/
        └── scenario.json
```

## 使用ライブラリ一覧

| 名前 | 種別 | 用途 |
|------|------|------|
| なし | Built-in | HTML / CSS / JavaScript / Canvas 2D のみで実装 |

## コンテナレベルのデータフロー

```mermaid
flowchart LR
    Browser["Browser / Viewer"] -->|HTTP :8887| Nginx["nginx container"]
    Nginx --> Index["index.html"]
    Nginx --> Summary["summary.html"]
    Nginx --> Narration["narration-script.json"]
    Nginx --> Scenario["data/scenario.json"]
```

## モジュールレベルのデータフロー

```mermaid
flowchart TD
    Scenario["scenario.json"] --> Loader["Scenario Loader"]
    Loader --> Timeline["Lifecycle Timeline Engine"]
    Timeline --> Metrics["Cumulative Contribution / Benefit Metrics"]
    Timeline --> Collapse["Break-even Failure Detector"]
    Metrics --> Bars["Generation Bar Renderer"]
    Collapse --> Fragments["Fragment Physics Renderer"]
    Bars --> Canvas["Canvas 2D Stage"]
    Fragments --> Canvas
    Metrics --> HUD["DOM HUD Panels"]
    HUD --> Viewer["Viewer"]
    Canvas --> Viewer
```
