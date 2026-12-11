# Couchpad（日本語名は検討中）公開ページ

iPhone アプリ「Couchpad」の紹介・Windows 版のダウンロード・サポート・プライバシーポリシー（GitHub Pages、日本語と英語）。
ここが元のファイルで、公開用の公開リポジトリ yamac-music/couchpad-site へはこのフォルダを写す（セキヨミなどと同じ）。

- 公開先: https://yamac-music.github.io/couchpad-site/ （英語は en/）
- Windows 版の exe は couchpad-site の Releases に `Couchpad.exe` という名前で置く。ページのリンクは
  https://github.com/yamac-music/couchpad-site/releases/latest/download/Couchpad.exe （最新のリリースを指す）
- App Store のボタンは公開前なので押せない形（`aria-disabled`）。公開したら `apps.apple.com/app/id…` のリンクに替え、
  `<meta name="apple-itunes-app" content="app-id=…">` も足す
- `images/og.png`（リンクを貼ったときのカード）と `images/hero.svg` は手で作ったもの。アイコンは `tools/make-icon.py`
- 見た目は DADS（`dads/`、出典は dads/NOTICE.md）の上に `style.css`。キーカラーはシアン
- 文言を変えるときは日本語と英語の両方を直す。アプリのメニューの言葉（トレイの「アプリを追加…」「つないだ iPhone」「取り消す」など）と合わせる
- 公開ページの HTML は `tools/make-site.py` で作る（`python3 tools/make-site.py site`）。HTML を直接直さない
