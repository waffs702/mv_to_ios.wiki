## 概要

![idfa](https://raw.githubusercontent.com/wiki/waffs702/mv_to_ios/images/ad/idfa.jpg)

* iOS14以降、広告配信の際に、ユーザが許可しない限り、IDFAが取得できなくなりました。
* アプリ起動時、IDFA取得のための許可を確認するためのメッセージダイアログ(App Tracking Transparency)を表示します。
* 一度表示されたメッセージダイアログは2度目以降は表示されなくなります。アプリを再インストールすると再度表示されます。
* 参考 : [App Tracking Transparency で許可をリクエストする](https://developers.google.com/admob/ios/ios14#request)

## 使い方

1. メッセージダイアログの文言の一部を変更する場合
  * `mv_to_ios/info.plist`を開きます。

  * `NSUserTrackingUsageDescription` に説明用の文言を設定します。
    ```xml
    <key>NSUserTrackingUsageDescription</key>
    <string>「許可」することで、より最適化された広告が表示されるようになります。</string>
    ```
