新規GitHub用：シール四隅検出・透視補正OCR（試験版）

1. ZIPを展開。GitHub Desktop → File → New repository で新規リポジトリを作成。
2. index.html、app.js、quad.jsを新リポジトリの直下へコピー。
3. OCRを動かすには、前回動作したPWAの vendor フォルダー全体を同じ階層へコピーする必要があります。
   vendor/tesseract.min.js、worker.min.js、各core、vendor/lang/eng.traineddata.gz 等。
4. 原材料マスタは社内情報の公開を避けるため同梱していません。画面からCSVを読み込んで照合します。
5. GitHub DesktopでCommit to main → Publish repository。GitHubサイトのSettings → Pages → Deploy from branch → main/(root)を選択。
6. iPad Safariで開き、写真選択 → 四隅自動検出 → 必要なら黄色い点を修正 → 透視補正 → OCR。

四隅検出は明るい領域の輪郭を近似する簡易方式で、箱の模様や反射に弱い場合があります。
黄色い四隅を手動修正できます。透視補正は射影変換を実装しています。
OCRの右上コードと使用期限日の範囲は仮設定です。app.js の roi([...]) を現物に合わせて調整してください。
OCR・iPad実機の検証は未実施です。OCR結果だけで使用許可を確定しないでください。
GitHub Pagesは公開サイトです。秘密のマスタをGitHubにアップロードしないでください。
