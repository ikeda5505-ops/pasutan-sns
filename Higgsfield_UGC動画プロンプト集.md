# 🎬 Higgsfield UGC動画プロンプト集
## パスタン奄美大島 × AI UGC Content

> **UGCとは**: ユーザー生成コンテンツ風の「リアル・生感・一般人が撮った」ように見せる動画スタイル。
> 縦型9:16、スマホ撮影風、素朴な口コミ感が命。

---

## 📱 UGCプロンプトの使い方

### generate_videoへの渡し方
```
model: seedance_2_0  （UGCならこれが最強）
aspect_ratio: 9:16
duration: 5  （または10）
prompt: 下記プロンプトをコピペ
```

### Reference Elementの挿入ルール
- キャラクターを指定するには `<<<element_id>>>` をプロンプト内に入れる
- 複数キャラ使用可能（ただし1〜2人推奨）
- ロケ（loc）も環境参照として組み合わせ可能

---

## 🌟 プロンプトセット①：キャラクターD × UGC食レポ

### バージョン1：「これ食べてみて！」系（王道UGC）

```
<<<cd4b99b0-a696-439d-9394-3482a4d57f2d>>> A young Asian woman with dark red hair in an updo and black square glasses resting on her head, wearing a white tank top, holds a smartphone vertically filming herself. She is sitting at a casual restaurant table with colorful pasta dishes in front of her. Handheld shaky vertical video, natural daylight, selfie angle. She picks up a fork, twirls some pasta, and brings it close to camera with wide excited eyes. Authentic UGC food review style. Vertical 9:16 format. No filters, raw authentic look. Japanese restaurant vibe.
```

**狙い**: 食レポ鉄板型。パスタを実際に食べる瞬間を映す。

---

### バージョン2：「正直レビュー」系（信頼感UGC）

```
<<<cd4b99b0-a696-439d-9394-3482a4d57f2d>>> Vertical handheld selfie video. Asian woman with dark red updo hair and black glasses on her head, white tank top. She's looking directly into camera with a serious but friendly expression, like she's about to give an honest review. Behind her is a cozy Japanese restaurant interior. She nods slowly then suddenly breaks into a huge smile. Raw authentic UGC style. Handheld, slightly unstable, natural lighting. 9:16 vertical.
```

**狙い**: 「正直に言うと…めちゃくちゃ美味しかった」系のリアクション前半。

---

### バージョン3：「POV来店」系（没入感UGC）

```
<<<cd4b99b0-a696-439d-9394-3482a4d57f2d>>> POV-style handheld vertical video. Asian woman with dark red updo hair, white tank top, walking into a warm-lit Japanese restaurant. She looks around at the interior, then turns to camera and gives a thumbs up with a big smile. Phone camera selfie angle. Authentic tourist/visitor feel. Slightly shaky handheld camera movement, natural warm lighting, 9:16 vertical format. UGC style.
```

**狙い**: 「初めて来た！」系来店UGC。

---

## 🌟 プロンプトセット②：さんご × UGC（スタッフ目線）

### バージョン1：「スタッフのリアルな一日」系

```
<<<4fcabb4f-04c7-4892-aaa9-7a31e7943090>>> Vertical handheld video. A slender young woman with long blonde highlighted hair, wearing a black cropped t-shirt and black wide pants, films herself at a Japanese restaurant behind the scenes. She holds a plate of beautiful pasta, smiles at camera, and does a little shrug like "I made this!" Natural backstage lighting, slightly shaky handheld. Authentic staff UGC video. 9:16 vertical, no filters.
```

---

## 🌟 プロンプトセット③：けいた × UGC（男性スタッフ系）

### バージョン1：「来てよ！」型呼び込みUGC

```
<<<6f9ede34-c46a-435b-aa0d-bb822504e043>>> Vertical handheld selfie video. Young Japanese man with black curly hair tied back, wearing a white knit beanie and white polo shirt. He's standing outside a restaurant, waving excitedly at camera with both hands like "come here!" Then he points behind him at the restaurant sign. Authentic UGC friend-recommendation style. Handheld shaky, natural outdoor lighting. 9:16 vertical format.
```

---

## 🌟 プロンプトセット④：マサツグ × UGC（オーナー系）

### バージョン1：「オーナーが直接語る」型

```
<<<b9694d44-33e0-46f5-beb5-e0064b08e631>>> Vertical handheld video. A muscular Japanese man in his 40s with slicked-back salt-and-pepper hair, chin beard, full sleeve tattoos, and silver chain necklace, sits behind a restaurant counter. He looks directly at camera with a warm but intense expression, then breaks into a genuine smile. Natural restaurant lighting. Handheld UGC style, slightly shaky. Close-up face shot. 9:16 vertical.
```

---

## 🌟 プロンプトセット⑤：D＋ロケ地コラボ（奄美・武家屋敷）

### 屋外ロケ×UGC

```
<<<cd4b99b0-a696-439d-9394-3482a4d57f2d>>> <<<ef438a0a-5267-4752-9f13-317d79f2a252>>> Handheld vertical video. Asian woman with dark red updo hair and white tank top filming herself walking through a traditional Japanese samurai residence garden in Kagoshima. She stops, looks at camera with amazed expression, then gestures at the surroundings like "can you believe this place?!" Natural outdoor lighting, travel vlog UGC style. Slightly shaky handheld. 9:16 vertical.
```

---

## 🌟 プロンプトセット⑥：複数キャラ登場型

### D＋さんご「友達と来た！」系

```
<<<cd4b99b0-a696-439d-9394-3482a4d57f2d>>> <<<4fcabb4f-04c7-4892-aaa9-7a31e7943090>>> Two young women sit across from each other at a restaurant table covered with pasta dishes. One has dark red updo hair and white tank top, the other has long blonde highlighted hair and black crop top. They clink their glasses, look at camera, and laugh together. Handheld vertical video filmed from side angle, warm restaurant lighting, UGC style. 9:16 format.
```

---

## 📋 プロンプト使用ガイド（Higgsfield generate_video）

```python
# seedance_2_0（UGC動画に最推奨）
model = "seedance_2_0"
aspect_ratio = "9:16"
duration = 5  # 5秒（TikTok向け）または10秒

# cinematic_studio_3_0（高品質版）
model = "cinematic_studio_3_0"  
aspect_ratio = "9:16"
duration = 5
```

### 強化ワード（UGC感アップ）
プロンプト末尾に追加すると効果的：
- `handheld shaky camera`
- `natural lighting, no filters`
- `authentic UGC style`
- `selfie angle vertical 9:16`
- `raw unpolished look`
- `smartphone camera quality`

### 弱めるNGワード（UGC感が死ぬ）
- `cinematic lighting` → プロっぽくなりすぎ
- `professional photography` → 広告感が出る
- `drone shot` → UGCじゃなくなる

---

## 🔢 全キャラクター Reference Element Quick Copy

```
キャラD:    <<<cd4b99b0-a696-439d-9394-3482a4d57f2d>>>
マサツグv2: <<<b9694d44-33e0-46f5-beb5-e0064b08e631>>>
マサツグ🕶: <<<3bb76dca-6b37-4615-9815-81e67d818f1c>>>
けいたv2:   <<<6f9ede34-c46a-435b-aa0d-bb822504e043>>>
さんご:     <<<4fcabb4f-04c7-4892-aaa9-7a31e7943090>>>
せいしょう: <<<3b9c44c4-3959-4878-85f9-b871a8cd39e1>>>
高木v4:     <<<3d9aa6e9-9197-49f9-90e6-ff2e1be46a29>>>
ちょび:     <<<d1fc1a82-84c4-40ac-80b9-cee54d16913e>>>
TGJロゴ:   <<<f8d7305c-3ef8-4d2b-9ab5-74e2f5d321f2>>>
武家屋敷:   <<<ef438a0a-5267-4752-9f13-317d79f2a252>>>
```

---

*Made by Claude for パスタン奄美大島 SNSチーム 🍝*
