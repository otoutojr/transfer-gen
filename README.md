# Transfer Command Generator

Kali と標的のあいだでファイルをやり取りするコマンドを、IP・ポート・ファイル名を入れるだけで組み立てるページ。

- ダウンロード（Kali → 標的）とアップロード（標的 → Kali）を、Windows / Linux ごとに iwr・curl・wget・scp ほかで出す
- Kali 側のサーバー（HTTP・PUT 受け口・ssh・SMB・nc）の起動コマンドも出す
- 入力はブラウザの localStorage にだけ保存する。外部への通信はしない

使うのは許可された演習環境・検証環境だけにすること。
