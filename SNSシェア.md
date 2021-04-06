## 概要

![ss1](https://raw.githubusercontent.com/wiki/waffs702/mv_to_ios/images/share/ss1.jpg)
![ss3](https://raw.githubusercontent.com/wiki/waffs702/mv_to_ios/images/share/ss3.jpg)

* RPGツクールのプロジェクトに、SNSシェア機能を追加できます。
* ゲーム画面のスクリーンショット画像と任意のテキストをtwitterやfacebook等のSNSへシェアできます。

## 使い方

1. [こちら](https://github.com/waffs702/mvz_plugins)から、以下のRPGツクールMZ/MV向けのプラグインをダウンロードします。
    * [MVZxNativeCore.js](https://raw.githubusercontent.com/waffs702/mvz_plugins/main/MZxNativeCore.js)
    * RPGツクールMZの場合は、[MZxNativeShare.js](https://raw.githubusercontent.com/waffs702/mvz_plugins/main/MZxNativeShare.js)
    * RPGツクールMVの場合は、[MVxNativeShare.js](https://raw.githubusercontent.com/waffs702/mvz_plugins/main/MVxNativeShare.js)

2. MVZxNativeCore.js,MZxNativeShare.jsの順番でRPGツクール上にプラグインを登録します。
    > `MVZxNativeCore.js`のプラグインパラメータの `デプロイ環境`について、
    > Android向けにデプロイメントする場合は、Androidを選択し、
    > iOS向けにデプロイメントする場合はiOSに切り替えるようにしてください。

3. RPGツクール上で、SNSシェアを呼び出すためのイベントを実装します。
    * 以下は例です。

      ![ss4](https://raw.githubusercontent.com/wiki/waffs702/mv_to_ios/images/share/ss4.jpg)

    * プラグインコマンドとして、`MZxNativeShare` `SNSシェア`を呼び出します。
      * 呼び出し時の引数に、スクリーンショットの撮影とテキストの変数番号を指定します。

      | 引数名 | 説明 |
      |--------|--------|
      | スクリーンショット撮影 | falseにすると、スクリーンショット画像は添付されません。 |
      | シェアするテキストの変数番号 | SNSへシェアするテキストが格納された変数番号を指定します。 |

        ![ss5](https://raw.githubusercontent.com/wiki/waffs702/mv_to_ios/images/share/ss5.jpg)

      * シェアするテキストの変数には例えば、任意の文字列、ハッシュタグやURLを代入します。

      ![ss6](https://raw.githubusercontent.com/wiki/waffs702/mv_to_ios/images/share/ss6.jpg)

    * このプラグインコマンドが実行されると、SNSシェアのUIが表示されます。

    * RPGツクールMVの場合はプラグインコマンドで`MVxNativeShare X Y`を呼び出します。
      |  | 引数名 | 説明 |
      |--------|--------|--------|
      | X | スクリーンショット撮影 | 1または0を指定します。1を指定するとスクリーンショット撮影します。0を指定するとスクリーンショットは撮影しません。 |
      | Y | シェアするテキストの変数番号 | SNSへシェアするテキストが格納された変数番号を指定します。 |

      ```
      例.  MVxNativeShare 1 105
      ゲーム中のスクリーンショット撮影し、シェアするテキストは105番の変数に格納されている文字列を使用します。
      ```
