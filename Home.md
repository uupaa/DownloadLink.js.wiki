DownloadLink.js はブラウザ上で生成した Blob データをダウンロードするためのリンクを生成します。

以下のようにすることで、自動的にダウンロードが始まります。

```js
if (DownloadLink.ready) {
    var data = new Uint8Array([ 1, 2, 3 ]);
    var blob = new Blob([ data ], { type: "application/octet-stream" });
    var link = new DownloadLink();

    link.create(blob, { fileName: "automatic.download" });
}
```

## Support Browsers

|                     | Automatic download | Need user gesture |
|---------------------|--------------------|-------------------|
| IE 10+              | :o:                | NO                |
| Edge                | :o:                | NO                |
| Firefox             | :o:                | NO                |
| PC Chrome           | :o:                | NO                |
| Chrome for Android  | :o:                | NO                |
| Mac Safari 10.1+    | :o:                | YES               |
| Mobile Safari 10.3+ | :o:                | YES               |

Safari はユーザゼスチャが必要なため、画面上にダウンロードリンクを追加し、クリックするとダウンロードが始まります。
