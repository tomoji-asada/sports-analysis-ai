# FormScope — スポーツフォーム解析

テニス・ゴルフなどのスポーツ動画をアップロードすると、**フォーム（骨格・関節角度）** と **弾道（ボール軌跡・速度）** を自動解析して可視化する Web アプリです。

![stack](https://img.shields.io/badge/stack-FastAPI%20%2B%20MediaPipe%20%2B%20OpenCV%20%2B%20React-blue)

## できること

- **フォーム解析** — MediaPipe Pose による 33 点の骨格検出、関節角度（肘・肩・膝）、体軸の前傾、肩・腰の回転量をフレーム単位で計測
- **弾道トラッキング** — 色ベースのボール検出＋フレーム間関連付けで軌跡を描画、速度（px/s）を算出
- **重要局面の自動検出** — ゴルフ：アドレス／トップ／インパクト／フォロースルー、テニス：レディ／インパクト／フォロースルー
- **テレメトリー連動** — グラフをクリックすると動画がその時刻にシーク、再生に合わせてカーソルが移動
- **オーバーレイ切替** — 解析オーバーレイ（骨格＋ボール軌跡）付き動画と原画をワンタッチで切替

## 構成

```
backend/            FastAPI + 解析パイプライン
  app/analysis/     pose.py（姿勢推定）, ball_tracker.py（ボール追跡）,
                    metrics.py（メトリクス）, pipeline.py（パイプライン）
  models/           pose_landmarker_full.task（MediaPipe モデル）
frontend/           React + Vite + TypeScript
samples/            デモ用サンプル動画（合成）
```

## ローカル開発

### バックエンド

```bash
cd backend
pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

> 初回起動時に `models/pose_landmarker_full.task`（約 9MB）が必要です。
> 未取得の場合:
> `curl -L -o models/pose_landmarker_full.task https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_full/float16/1/pose_landmarker_full.task`

### フロントエンド

```bash
cd frontend
npm install
npm run dev   # http://localhost:5173 （/api と /media は :8000 へプロキシ）
```

## API

| メソッド | パス | 説明 |
|---|---|---|
| POST | `/api/analyze` | 動画＋`sport`（`golf`/`tennis`）を送信 → 解析結果 JSON を返却 |
| GET | `/api/health` | ヘルスチェック |
| GET | `/media/{file}` | 解析済み動画（H.264）配信 |

解析結果 JSON には以下が含まれます:

- `frames[]` — 各フレームの骨格ランドマーク・ボール位置・関節角度
- `metrics[]` — スポーツ別の計測サマリー（背骨傾斜、捻転差、ボール速度など）
- `key_frames[]` — 重要局面（ラベル・時刻）
- `annotated_video_url` / `original_video_url` — オーバーレイ付き／原画の動画

## 注意事項

- 解析解像度は幅 768px、サンプリング 15fps（最大 420 フレーム）に制限されます
- ボール速度はキャリブレーション未適用の **px/s** です。実スピード（km/h）を出すには既知の実寸基準（例: コート幅）によるキャリブレーションが必要です（今後の拡張予定）
- 撮影は **全身が映る横向き・固定カメラ** が最適です。逆光・激しい動き・極端な遠距離は精度が下がります

## 今後の拡張

- キャリブレーション機能（実寸基準の指定 → km/h 換算）
- 理想フォームとの比較（プロスイングデータとの差分表示）
- クラブ／ラケットの物体追跡によるスイング軌道
- 複数スイングの比較・履歴管理