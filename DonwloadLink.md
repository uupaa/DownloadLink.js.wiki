## Namespace

Entity of DownloadLink module is located in the global.WebModule.DownloadLink.  
If you want [publish to global namespace](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> DownloadLink モジュールの実体は、global.WebModule.DownloadLink にあります。  
> [global 名前空間に直接公開](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)する事もできます。その場合は global.DownloadLink でもアクセス可能になります。


## API

- [new DonwloadLink(...)](#new-downloadlink)
    - [DonwloadLink#create](#downloadlinkprototypecreate)
    - [DonwloadLink.ready](#downloadlinkready)


## new DownloadLink

new DonwloadLink() でインスタンスを生成します。

## DownloadLink.prototype.create

DownloadLink#create(**buffer**:TypedArray|ArrayBuffer|Array|String, **options**:Object = null):void でダウンロードリンクを作成し可能ならば自動的にダウンロードを開始します。

- **buffer** には `new Blob([...])` に指定可能な値を指定できます
- Safari では自動ダウンロードは制限されているためユーザが意図的にダウンロードボタンをクリックする必要があります
- **options** には以下のプロパティを指定できます

    | property  | default value | 機能 |       
    |-----------|---------------|------|
    | fileName:String | "default.bin" | ダウンロードファイル名の指定 |
    | mimeType:String | "application/octet-stream" | MimeType の指定 |
    | linkText:String | "download" | ダウンロードリンクのテキスト(Safari用) |
    | linkStyle:String | "DownloadLink" | ダウンロードリンクのCSSクラス名(Safari用) |
    | parentNode:Node | document.body | ダウンロードリンクの親Node(Safari用) |

```js
if (DownloadLink.ready) {
    var link = new DownloadLink();

    link.create(new Uint8Array([1,2,3]), { fileName: "automatic.download" });
}
```

## DownloadLink.ready

DownloadLink.ready:Boolean は a.download または同等の機能をサポートしているブラウザで true になります。




