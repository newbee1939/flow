# Architecture — Newsletter Rewriter

ステータス: ドラフト

## ゴール

購読中のメルマガを Claude API で平易な日本語に書き換え、
自分の Gmail に再配信する（個人用途のみ）。

## 仕組み

```
[Cron Trigger: 火曜 22:00 JST]
        │
        ▼
┌────────────────────────────────────┐
│ Cloudflare Workers (scheduled)     │
│  1. Gmail から最新の対象メール1通取得│
│  2. Claude で平易化                 │
│  3. Gmail で自分宛に送信            │
└──────┬───────────────────┬─────────┘
       ▼                   ▼
   Gmail API          Anthropic API
```

状態を持たない（DB・ラベルなし）。
週次 cron が走った時点の最新メルマガ1通だけを処理する。

## コンポーネント

| | 役割 | 料金 |
|---|---|---|
| Cloudflare Workers | scheduled handler で全処理 | Free 枠内 |
| Anthropic API | 本文の平易化 (claude-sonnet-4-6) | 従量（要件外） |
| Gmail API | メール取得・送信 | 無料 |

## リポジトリ構成

```
~/work/
├── flow/           # newsletter-rewriter (private)
│   ├── src/        # index.ts, gmail.ts, claude.ts, prompt.ts
│   ├── wrangler.toml
│   └── package.json
└── terraform/      # Cloudflare 側を IaC（Worker / Cron）
```

## 割り切り

- 冪等性管理なし。cron 二重発火時は同じメルマガを2通送る可能性が
  あるが、個人用途なので許容。
- メルマガ未着の週は先週分を再送しうる。気になる場合のみ Gmail 検索に
  newer_than:7d を付与（状態は持たない）。

## 未決事項

1. 対象メルマガの件名・差出人（仮値で進めて後で差し替え）
2. newer_than:7d 絞り込みを入れるか
