# 🍝 パスタン奄美大島 SNSプロジェクト — Claude自動読込コンテキスト

このファイルは新セッション開始時に自動で読み込まれます。

---

## ⚠️ セキュリティ制約（絶対順守）

- **TikTok投稿は必ずユーザー承認後のみ** — `tiktok_publish`は自動呼び出し禁止
- **正しいTikTokアカウント**: @passetemps14 / connector `1ed154eb-bef6-4a6d-a32f-8feb9f1d3d8f`
- **絶対禁止connector**: `0037978d-cbf7-4fe3-b31b-e59599b99eb1`（誤アカウント・投稿禁止）
- **Higgsfield動画**: プロンプトを必ずユーザーに確認してから → ユーザー自身がHiggsfieldにコピペして実行。Claudeは `generate_video` を自動呼び出し禁止

---

## 🔢 全キャラクター Reference Element ID（Higgsfield）

```
キャラD:    <<<cd4b99b0-a696-439d-9394-3482a4d57f2d>>>
マサツグv2: <<<b9694d44-33e0-46f5-beb5-e0064b08e631>>>
マサツグ🕶: <<<3bb76dca-6b37-4615-9815-81e67d818f1c>>>
けいたv2:   <<<6f9ede34-c46a-435b-aa0d-bb822504e043>>>
さんご:     <<<4fcabb4f-04c7-4892-aaa9-7a31e7943090>>>
ゆうな:     <<<e2145ab4-e15e-404b-a9cf-dce181924ae8>>>
せいしょう: <<<3b9c44c4-3959-4878-85f9-b871a8cd39e1>>>
高木v4:     <<<3d9aa6e9-9197-49f9-90e6-ff2e1be46a29>>>
ちょび:     <<<d1fc1a82-84c4-40ac-80b9-cee54d16913e>>>
TGJロゴ:   <<<f8d7305c-3ef8-4d2b-9ab5-74e2f5d321f2>>>
武家屋敷:   <<<ef438a0a-5267-4752-9f13-317d79f2a252>>>
店内背景:   <<<1ef94b4f-6ee8-40cb-9b2b-572a53e2c2cd>>>

--- 幽霊キャラクター（ホラー・ハロウィン用）---
幽霊1:     <<<81199a4d-153e-415c-a91d-03e5f3223a3e>>>
幽霊2:     <<<b72a7867-ec2c-4a80-af60-ee67e9882d1d>>>
幽霊3:     <<<055e73a9-b9b4-4e32-9b9d-afe71de5589b>>>
幽霊4:     <<<a094386f-a718-41e2-8900-c3c5f7bf22e3>>>
幽霊5:     <<<773cbf34-8332-4723-ae41-8a92b2cfab49>>>
幽霊6:     <<<6b27c404-9ff1-4418-91f9-9d84ee6e021b>>>
幽霊7:     <<<4bde69e5-dcdb-422a-b842-e632e9c32919>>>

--- 実写素材（パスタン店舗写真）---
店内実写背景（パスタン）: <<<ef1cf1e0-5414-46cb-995e-abd09d218e11>>>
Tボーンステーキ（パスタン）: <<<ea14555e-238d-44b4-832b-7dd8b3ac9bf6>>>
```

**MCP ID (Higgsfield)**: `47ff0d1a-f799-4b84-ade1-e6dc88947a10`

---

## 🎬 Higgsfield 動画モデル早見表

| モデル | 用途 |
|--------|------|
| `seedance_2_0` | **UGC動画（最推奨）** リアル・手持ち感 |
| `cinematic_studio_3_0` | 高品質・映画的プロモ動画 |
| `kling3_0` | 長尺・複雑シーン |
| `minimax_h3` | 実験的 |

**UGC基本設定**: `aspect_ratio: 9:16 / duration: 5〜10秒 / generate_audio: false（口パクのみ）`

---

## 🤖 利用可能スキル一覧（最新）

### SNS・マーケティング系
| スキル | トリガー |
|--------|---------|
| `social-media-skills:*` | SNS投稿・キャプション・動画スクリプト全般 |
| `anthropic-skills:tgj-sns-qa-standard` | TGJ投稿のQAチェック（事実確認→タイ語チェック→目視確認） |
| `social-media-skills:tiktok-script` | TikTok動画スクリプト作成 |
| `social-media-skills:reels-script` | Reels動画スクリプト作成 |
| `social-media-skills:caption-writer` | キャプション文作成 |

### キッズYouTube系（NEW）
| スキル | トリガー |
|--------|---------|
| `anthropic-skills:kids-yt-researcher` | バズ動画500万回超の分析・型の抽出 |
| `anthropic-skills:kids-yt-producer` | 1本まるごと企画→作詞→絵コンテ→伴奏生成→映像指示 |
| `anthropic-skills:kids-yt-publisher` | 公開前チェック・多言語タグ・公開後振り返り |

### ドキュメント・整理系（NEW）
| スキル | トリガー |
|--------|---------|
| `anthropic-skills:messy-notes-to-one-pager` | 雑メモ・議事録を1ページまとめに変換 |
| `anthropic-skills:docs` | 共有・コラボ向けドキュメント作成 |
| `anthropic-skills:deep-research` | 多ソース横断リサーチ＋レポート生成 |

### ビジネス戦略系（NEW）
| スキル | トリガー |
|--------|---------|
| `anthropic-skills:templetech-advisory-board` | TempleTech事業の意思決定を6専門家視点で検討 |

---

## 📋 プロジェクトの主要ファイル

| ファイル | 内容 |
|----------|------|
| `SNSチーム_最新完全構成.md` | チーム全体構成・スキル一覧・ルール |
| `Higgsfield_UGC動画プロンプト集.md` | 全キャラUGCプロンプト6セット |

---

## 👥 SNSチームキャラクター一覧

| キャラ | 役割 | 特徴 |
|--------|------|------|
| **キャラD** | AI Influencer | 暗赤色アップヘア・黒縁メガネ・白タンクトップ |
| **マサツグ** | オーナー | 筋肉質・白髪交じりオールバック・タトゥー・銀チェーン |
| **けいた** | スタッフ♂ | 黒天然パーマ結び・白ニット帽・白ポロシャツ |
| **ゆうな** | スタッフ♀（新） | 黒キャップ・茶髪ボブ・黒エプロン・グレーパンツ |
| **さんご** | スタッフ♀ | 金髪ハイライト・黒クロップT・黒ワイドパンツ |
| **せいしょう** | キャラ | — |
| **高木** | キャラ | — |
| **ちょび** | マスコット | — |

---

## 🚀 よく使う操作

### Higgsfield プロンプト作成（Claude作成→ユーザーがコピペ実行）
```
【重要】Claudeはプロンプトを作成して見せるだけ。
ユーザーが確認・修正 → ユーザー自身がHiggsfieldにコピペして生成する。

プロンプト雛形:
model: seedance_2_0
aspect_ratio: 9:16
duration: 5
generate_audio: false  ← 必須（口パクのみ）
prompt: <<<element_id>>> + プロンプト文（英語）
```

### Higgsfield 画像生成
```
generate_image:
  model: flux_1_1_pro (または seedance_image)
  prompt: <<<element_id>>> + プロンプト文
```

### キッズYouTube制作フロー
```
1. kids-yt-researcher → バズ動画分析・型の抽出
2. kids-yt-producer   → 企画→作詞→絵コンテ→伴奏→映像指示（1本まるごと）
3. kids-yt-publisher  → QAチェック→多言語タグ→公開→振り返り
```

### TGJ SNS投稿フロー（QA標準）
```
tgj-sns-qa-standard スキルを使用:
1. 情報源ドキュメント確認（事実確認先行）
2. タイ語二段階チェック
3. 確認用PDF（日付入り二言語）作成
4. 目視確認後に投稿
```

---

*このファイルを更新すれば次セッションから即反映されます 🍝*
