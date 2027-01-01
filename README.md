# csharplab-legal

「C#体験図鑑 / C# Lab」のサポートサイト（GitHub Pages）。

- `/` — サポートトップ（FAQ 付き）
- `/privacy/` — プライバシーポリシー（日英）
- `/terms/` — 利用規約（日英）

公開URL: https://non-migi.github.io/csharplab-legal/
（App Store Connect のサポート URL は `/`、プライバシーポリシーの URL は `/privacy/`。アプリ側の `AppStore/_common/*.txt`）

## メモ

構成と見た目は、姉妹の図鑑アプリのサポートサイトを元にしている。違いは次のとおり。

- **集めるのは、匿名の利用状況（Aptabase）と、設定から送る「不具合・要望・感想」（Google フォーム、匿名）だけ。** 広告は無い（2027-01-01、ビルド 7 から）。
  アプリ側の `CSharpLab/PrivacyInfo.xcprivacy`・`Core/Analytics.swift`、App Store Connect の申告と同じ内容。
  **集めるものを変えたら、ここと、その 3 つを一緒に直す。**
- 端末内に保存するものを増やしたら（`ProgressStore` / `QuizProgress` / `@AppStorage`）、プライバシーポリシー 2 章の表を直す。
- 「Microsoft とは無関係の個人による学習アプリ」の表記を、トップ・プライバシーポリシー 9 章・利用規約 4 章に入れた。
- 利用規約 3 章に、表示は「あらかじめ実際に動かした記録」で、アプリの中でコードは実行できないこと、
  4 章に、コンパイルエラーの文面が Roslyn（MIT）の出力であることを書いた。
- 画面の名前（「設定 → 購入を復元」「設定 → 進みを消す」「設定 → ライセンス」「確かめた環境」、英語は Restore purchase / Reset progress / Licenses / Verified with）は
  アプリの文言に合わせる。英語の文言が決まったら見比べて直す。
