---
name: music-listen
description: Use after reading the score, to check what the score cannot show - timbre, mix, masking, loudness, clipping, real onset timing - and to screen out obvious failures with an audio-analysis tool before a person hears anything.
---

# 耳で測る: 譜に無い物だけ

（曲の仕事でまだ `music` を開いていなければ、先に開く。）

譜で判じられる事は music-read で済ませる。ここで見るのは、譜に無い物。

## 譜に無い物

- 音色と、音色が時間でどう動くか
- 混ざり。ある音が別の音に隠れていないか、帯がぶつかっていないか
- 大きさ、頂点、割れ、DC、低い帯の段差（場面の入りで何 dB 跳ぶか）
- 鳴った時刻のずれ（楽器の頭の遅れ、弾き方の層の後）
- 曲全体の読み（chip、game、cheap、サイレン、お葬式など、明らかな失敗）

## 道具

- 音声分析の道具。メーター（LUFS、頂点、ノイズ床）は数、時間軸は何がいつ、説明は読み、前後比較は A/B。
- 自前の物差し（打ちの突き出し、帯の埋まり、層ごとの読み）を足してよい。

## 使い方

- 機械は、明らかな失敗を落とすふるい。良し悪しは決めない。上手と下手も分けない（同じ曲の上手と下手の演奏で、読みの z がほぼ同じだった）。
- 全体で読む。良い窓だけを選んで報告しない。
- 前と後は、同じ条件、同じ大きさで。
- 数を狙って直さない。数は壊れていないかを見る物。
- 描画のキャッシュは切って、直したばかりの音で測る。

## 出す物

測った数（大きさ、頂点、割れ、段差）、読み、明らかな失敗の有無。聴けていない物は、聴けていないと書く。
次は music-ears。
