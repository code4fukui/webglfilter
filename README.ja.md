# webglfilter
The Japanese README is here: [README.ja.md](README.ja.md)

このプロジェクトは、画像やビデオストリームに適用できるWebGLベースのフィルタのセットを提供します。フィルタには、グレースケール、モノクローム、モザイク、ボックスブラー、ガウシアンブラー、シャープ化、エッジ検出などの各種畳み込みフィルタが含まれています。

## デモ
フィルターのデモを GitHub Pages で見ることができます: [https://code4fukui.github.io/webglfilter/](https://code4fukui.github.io/webglfilter/)

## 機能
- グレースケールフィルター
- モノフィルター
- モザイクフィルター
- コンボリューションベースのフィルター:
  - ボックスブラー
  - ガウシアンブラー
  - シャープ
  - アンシャープ
  - エッジ検出
  - エンボス
- ビデオストリームにフィルターを適用できます

## 要件
このプロジェクトには、WebGLをサポートする最新のWebブラウザが必要です。

## 使用方法
フィルタを使用するには、対応するJavaScriptファイルから関連する関数とシェーダソースをインポートできます。例えば、グレースケールフィルタを使用するには:

```javascript
import { init, filterImage } from './filter.js';
import { getVertexShaderSource, getFragmentShaderSource } from './grayscale.js';

init(canvas, getVertexShaderSource(), getFragmentShaderSource());
filterImage(canvas, videoElement);
```

プロジェクトのHTMLファイルにさらに使用例があります。

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
