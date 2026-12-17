# XLM Tip widget

A lightweight Stellar Lumens (XLM) tipping and payment button that can be embedded by pasting a single HTML snippet. It generates payment requests locally in the browser.

## How to use

1. Copy all of [`XLMtipwidget.html`](XLMtipwidget.html) into the body of your page.
2. In `data-destination`, replace `YOUR_STELLAR_ADDRESS_HERE` with your public Stellar receiving address starting with `G`. The widget uses only the public address.
3. Set the optional `data-memo` to a text memo of up to 28 UTF-8 bytes, or leave it empty to omit it. The widget sends `MEMO_TEXT`. If your exchange requires `MEMO_ID`, use a different Stellar receiving address for this widget. The memo is recorded on-chain if the payment is submitted.

Visitors can enter 0.0000001 to 100000 XLM with up to seven decimal places. Use a period as the decimal separator. **Open Stellar wallet** hands off the request to a compatible SEP-0007 wallet. **Show payment QR code** displays the same request for scanning. Visitors review and sign the payment in their wallet.

QR display loads qrcode-generator 2.0.4 from jsDelivr with a Subresource Integrity check. The **Open Stellar wallet** button is available if the QR library fails to load.

## XLMチップウィジェット

HTML断片を1つ貼り付けるだけで、WebページにStellar Lumens（XLM）のチップ用ボタンを設置できます。送金リクエストはブラウザ内で作成されます。

## 使い方

1. [`XLMtipwidget.html`](XLMtipwidget.html) の内容をすべてWebページの本文に貼り付けます。
2. `data-destination` の `YOUR_STELLAR_ADDRESS_HERE` を、ご自身の `G` で始まるStellar公開アドレスに変更します。
3. テキストメモを付ける場合は、`data-memo` にUTF-8で28バイト以内の値を指定します。空にすると省略できます。このウィジェットは `MEMO_TEXT` を送信します。取引所が `MEMO_ID` を指定している場合は、このウィジェットに別のStellar受取アドレスを設定してください。送金が実行されると、メモはブロックチェーン上に記録されます。

送金額は `0.0000001`〜`100000` XLMで、小数点にはピリオドを使います。**Open Stellar wallet** でSEP-0007対応ウォレットを開くか、**Show payment QR code** で読み取り用のQRコードを表示できます。送金内容の確認と署名はウォレットで行います。

QR表示にはjsDelivrから取得する固定バージョンのライブラリを使用し、ファイルの完全性を検証します。読み込めない場合も **Open Stellar wallet** を使用できます。

## Brand assets / ブランド素材

The XLM symbol is the original [token icon from Stellar Laboratory](https://github.com/stellar/laboratory/blob/84a69c0d92ea847cbf9326ef0082dbf0a7f22c4e/public/images/token-icon-xlm.png), embedded in the HTML. Its use is subject to the [Stellar Brand Policy](https://stellar.org/brand-policy). The MIT license applies to the widget code. Keep the trademark and independent software notices displayed with the widget.

“Stellar” is a trademark of the Stellar Development Foundation. All rights reserved. This is independent software, not affiliated with, sponsored or endorsed by the Stellar Development Foundation.

XLMのシンボルは [Stellar Laboratoryの公式トークンアイコン](https://github.com/stellar/laboratory/blob/84a69c0d92ea847cbf9326ef0082dbf0a7f22c4e/public/images/token-icon-xlm.png) をHTMLに埋め込んでいます。素材の利用には [Stellar Brand Policy](https://stellar.org/brand-policy) が適用され、ウィジェットのコードにはMITライセンスが適用されます。商標および独立したソフトウェアである旨の表記は、ウィジェットと一緒に表示してください。

「Stellar」はStellar Development Foundationの商標です。すべての権利は同財団に帰属します。本ソフトウェアは独立したものであり、Stellar Development Foundationとの提携、協賛、推奨関係はありません。

[MIT License](LICENSE) · [qrcode-generator 2.0.4 (MIT)](https://github.com/kazuhikoarase/qrcode-generator/tree/js2.0.4/js)
