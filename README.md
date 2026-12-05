# RikuLove Neglect

『RikuLove Neglect』は、Unityで個人制作しているノベルゲーム『RikuLove』の続編です。主人公は恋人と過ごす日々の中で、彼女の言葉や行動にどう向き合うかを選びます。プレイヤーの選択によって物語が分岐し、ハッピーエンドを目指します。

## ゲームの仕組み

シナリオは自作の記法で書き、Unity側のC#スクリプトで読み取って再生します。会話や地の文に加えて、背景・立ち絵・音楽の切り替え、フェード、選択肢、変数の更新をシナリオに記述できます。

たとえば、背景を切り替えてから会話を表示する場面は、次のように書きます。

```text
<背景:1>
彼女「おかえり」
あなた「ただいま」
```

この記法でシナリオを書きやすくするために、VS Code拡張 [RikuNovel](https://github.com/T-yshida/rikunovel) も制作しています。拡張は `.story.txt` ファイルの構文ハイライトやスニペットに対応しています。記法の詳細は [RikuNovelの記法ドキュメント](https://github.com/T-yshida/rikunovel/tree/main/ruleMarkdown) を参照してください。

## 開発環境

| 項目 | バージョン・用途 |
| --- | --- |
| Unity | 2022.3.62f3 |
| C# | シナリオの読み取りとゲーム進行 |
| TextMeshPro | 会話や地の文の表示 |

## Unityで開く

1. Git LFSを利用できる環境で、次のコマンドを実行します。日本語フォントのアセットはGit LFSで管理しています。

   ```bash
   git lfs install
   git clone https://github.com/T-yshida/RikuLoveNeglect.git
   cd RikuLoveNeglect
   git lfs pull
   ```

2. Unity Hubにプロジェクトフォルダを追加し、Unity 2022.3.62f3で開きます。
3. Projectウィンドウから `Assets/Scenes/TitleScene.unity` を開き、Unityエディターの再生ボタンを押します。
