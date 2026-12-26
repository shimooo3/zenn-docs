---
title: "新年度に合わせて、pc内の環境を整えよう"
emoji: "🐮"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: []
published: false
---

```bash
$
```

## pcのストレージ整理
全体の使用量を見る
```bash
$ df -h
```
ルートから大きいディレクトリを順に探す
```bash
$ sudo du -h --max-depth=1 / 2>/dev/null | sort -hr | head -20
```
パッケージマネージャのキャッシュを削除
```bash
$ uv cache clean
$ pip cache purge
```

huggingfaceのキャッシュを削除
huggingface-cliのインストール
```bash
$ pip install -U "huggingface_hub[cli]"
```
キャッシュの列挙
```bash
$ hf cache ls
```
キャッシュのモデル削除
```bash
$ hf cache rm model/gpt2
```

以降はひたすら、上から大きいフォルダを特定し、地道に消していきます。

## 