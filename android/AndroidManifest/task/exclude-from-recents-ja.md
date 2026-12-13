Title: Activityを最近の履歴に出ないようにする

Priority: 20

通知から開いて、内容を確認したり返信したりして閉じるだけの画面があります。
こういう画面が最近の履歴にカードとして残ると、用の済んだ画面に戻れてしまいます。 `excludeFromRecents` を使うと、その画面のタスクを最近の履歴に出さないようにできます。

履歴に出ないようにするには、Activity に `android:excludeFromRecents="true"` を付けます。
 
```xml
<activity
    android:name=".NotificationDetailActivity"
    android:excludeFromRecents="true" />
```
