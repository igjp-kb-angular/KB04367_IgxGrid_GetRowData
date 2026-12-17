# [Ignite UI for Angular 10.2 新機能] igxGrid(IgxTreeGrid,IgxHierarchicalGrid)の特定行のデータを取得する

IgxGrid で、選択されている行のデータを `getRowData` メソッドで取得するサンプルです。
`getRowData` メソッドはバージョン 10.2.0 で追加され、プライマリーキーなどを指定して行のデータを取得できます。
このサンプルでは、行を単一選択できるグリッドで、ボタンをクリックすると、選択されている行のデータをコンソールに出力します。

詳しい解説は、KB 記事「[[Ignite UI for Angular 10.2 新機能] igxGrid(IgxTreeGrid,IgxHierarchicalGrid)の特定行のデータを取得する](https://kb.jp.infragistics.com/?p=4367)」を参照してください。

## ポイント

- [src/app/home/home.ts](src/app/home/home.ts): `selectedRows` の先頭のプライマリーキーを `getRowData` に渡して、行のデータを取得しています。
- [src/app/home/home.html](src/app/home/home.html): `rowSelection` を `single` にした IgxGrid と、データを取得するボタンを配置しています。
- [src/app/home/data.ts](src/app/home/data.ts): グリッドに表示するデータです。

## 実行方法

Node.js と npm が必要です。以下のコマンドで実行できます。

```powershell
npm ci
npm run dev
```

動作を確認するには、行を選択してボタンをクリックし、ブラウザーの開発者ツールのコンソールを見てください。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
