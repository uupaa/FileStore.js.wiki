FileStore.js はファイルシステムに対するファイルの書き込み機能を提供します。

| 環境            | 書き込み先          | 機能制限                   |
|-----------------|-------------------|----------------------------|
| Browser         | ブラウザ内のSandBox | 最大2MB, ディレクトリは扱えない |
| Worker          | ブラウザ内のSandBox | 最大2MB, ディレクトリは扱えない |
| Node.js         | OS の FileSystem  | FileSystemの制限に従う  |
| NW.js           | OS の FileSystem  | FileSystemの制限に従う  |
| Electron        | OS の FileSystem  | FileSystemの制限に従う  |


## 書き込んだファイルを確認する

Chrome では以下の方法で書き込んだファイルを確認できます。

1. [chrome://flags/#enable-devtools-experiments](chrome://flags/#enable-devtools-experiments) を有効にし、 DevTools/settings/Experiments/FileSystem inspection を チェックし Chrome を再起動します

2. Resource タブの、 FileSystem で inspect できます