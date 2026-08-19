# AI Drive Concierge

「最短ルート」ではなく、「最高のドライブ体験」を提案するナビゲーションアプリ。

## 🚗 Concept
既存のナビゲーションアプリ（Google Maps等）は「最短時間」「最短距離」に最適化されています。しかし、スポーツカーでのドライブや気分転換を目的とした運転において、それは必ずしもベストな選択ではありません。

本アプリは、LLM（大規模言語モデル）を用いた対話を通じてユーザーの曖昧な気分（例：「山道を走りたい」「海沿いを流したい」「渋滞は避けたい」）を汲み取り、ワインディングロードや景色の良い道を優先した独自の経路探索を行うルーティングサービスです。

## 🛠 Tech Stack
- **Frontend:** Flutter, MapLibre GL
- **Backend:** Spring Boot (Kotlin)
- **Routing Engine:** Valhalla (OSMベース)
- **AI / LLM:** Gemini API
- **Infrastructure:** Google Cloud (Cloud Run)

## 🗺 Roadmap (MVP)
- [ ] 固定の2点間で、Valhallaを用いた独自ルートの生成（ワインディング優先等）
- [ ] Gemini APIを活用した、自然言語からのルート条件（Waypoints）生成
- [ ] Flutterでの地図描画（MapLibre）と経路（Polyline）の表示
