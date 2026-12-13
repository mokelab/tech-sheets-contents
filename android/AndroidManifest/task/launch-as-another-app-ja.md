Title: 他のアプリのように起動させる

Priority: 10

Androidでは1つのアプリの中に、ランチャーからも最近の履歴からも、別のアプリのように見える画面を用意できます。
たとえば、メインの画面とは別に「デバッグ用の画面」を独立したアイコンとして置く、といった使い方です。

## ランチャーに別のアイコンを出す

`MAIN` / `LAUNCHER` の intent-filter を持つ Activity は、ランチャーにアイコンとして並びます。2つの Activity に付ければ、アイコンが2つ出ます。
アイコンと名前は Activity ごとに指定できます。

```
<application
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name">
 
    <activity
        android:name=".MainActivity"
        android:exported="true">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
 
    <activity
        android:name=".DebugActivity"
        android:exported="true"
        android:icon="@mipmap/ic_debug"
        android:label="@string/debug_name">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
</application>
```

しかし、これだけでは別のアプリのようになりません
 
アイコンは2つになりますが、デバッグ用のアイコンから開いた画面は、最近の履歴で別のカードになりません。メインのアプリと同じタスクに入ってしまいます。
 
理由は、同じアプリの Activity が、何も指定しなければ全部同じ taskAffinity（どのタスクに属したいか）を持っているからです。デフォルトの値はパッケージ名です。

## taskAffinity を設定する

別のアプリのように見せたい Activity に、パッケージ名とは違う `taskAffinity` を付けます。


```
<activity
    android:name=".DebugActivity"
    android:exported="true"
    android:icon="@mipmap/ic_debug"
    android:label="@string/debug_name"
    android:taskAffinity="${applicationId}.debug">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```


これで、デバッグ用のアイコンから開いた画面は自分専用のタスクで動き、最近の履歴でもメインのアプリとは別のカードとして並びます。履歴のカードに出るアイコンと名前も、`DebugActivity` に指定したものになります。

## 注意する点
 
別のアプリのように見えるのは、ランチャーと履歴の上だけです。

- 同じアプリなので、データ（ファイル、データベース、SharedPreferences など）は共有されます
- `android:process` を指定しない限り、同じプロセスで動きます
- アプリ情報の画面やアンインストールは、2つまとめて1つのアプリとして扱われます

うまく使うとデバッグ作業が便利になります。


うまく使うとデバッグ作業が便利になります。

