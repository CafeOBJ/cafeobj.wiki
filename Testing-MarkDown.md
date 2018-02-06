Content provider shares everything (GrantAllUris)
=================================================

警告されている問題点
--------------------

ContentProviderが提供するすべてのリソースへのアクセスが他のアプリに許可される設定のため、大事な情報が漏洩したり、改ざんされるリスクがあります。

対策のポイント
--------------

原則として、アクセスを許可するリソースは最小限に限定してください。
アクセス許可は、要件に応じて以下のいずれかもしくはすべてを実施することで行います。

-   アクセス許可するリソースを特定のパス以下に限定する
-   リソースを個別に指定し、アクセスを許可する

また、より適切なアクセス制御を行うために[「Content provider does not require permission」][1]の項も参照してください。

対策の具体例
------------

### アクセス許可するリソースを特定のパス以下に限定する

下の例では、`/forsharing/thisonly/`以下にアクセスを限定するため、`android:pathPrefix`属性によってパスを指定しています。
```xml:manifest.xml
<provider
  android:name=...
  android:authorities=...
  android:exported="true" >
  <!-- 許可するフォルダーを限定して指定する -->
  <grant-uri-permission android:pathPrefix="/for_sharing/this_directory_only/" />
</provider>
```

### リソースを個別に指定し、アクセスを許可する

下の例では、`android:path`や`android:pathPattern`属性によって個別に指定することで、アクセス許可するリソースを限定しています。
```xml:manifest.xml
<provider
  android:name=...
  android:authorities=...
  android:exported="true" >
  <!-- /address.txt はアクセスを許可する -->
  <grant-uri-permission android:path="/address.txt" />
  <!-- /all_data/ の下は share*.dat というパターンに一致する名前をもったリソースに限定してアクセスを許可する -->
  <grant-uri-permission android:pathPattern="/all_data/share*.dat" />
</provider>
```

不適切な例
----------

### パスの指定ですべてのリソースをアクセス可能としている

次に示す例は、パス指定の3種の方法`andorid:path`、`android:pathPrefix`、および`android:pathPttern`によってアクセス可能なリソースのパスを指定していますが、どれもすべてのリソースに対するアクセスを許可する設定になっています。
> **注意** `<grant-uri-permission android:pathPattern=".*" />`というパス指定は、0個以上の文字列(つまり任意のパス)を表し“/” と同じ意味になりますが、Lintはこれを検知しません。このようなワイルドカードを含むパターン指定は誤って記載することがよくあるため、意図したパスが正しく表現されていることを十分に確認してください。

```xml:manifest.xml
<provider
  android:name=...
  android:authorities=... >
  <!-- すべてへのアクセスを許可する指定の例。Lintはこれらを検出する -->
  <grant-uri-permission android:path="/" />
  <grant-uri-permission android:pathPrefix="/" />
  <!-- 下のパスパターンの指定はすべてのリソースへのアクセスを許可する設定になっているがLintでは検出されないため注意すること -->
  <grant-uri-permission android:pathPattern=".*" />
</provider>
```
Lintはパスの指定が “/” となっているものを探し、それらを発見すると次のような警告を発します。

-   Lint結果(Warning)  
    Content provider shares everything; this is potentially dangerous.

外部リンク
----------

-   [Content Provider | Android Developers](https://developer.android.com/reference/android/content/ContentProvider.html)
-   [Content Provider のガイド](https://developer.android.com/guide/topics/providers/content-providers.html)
-   [Android アプリのセキュア設計・セキュアコーディングガイド](http://www.jssec.org/dl/android_securecoding.pdf)  
    「4.3 Content Provider を作る・利用する」に Content Provider を安全に使用するための指針や実装例が解説されています


[1]:ExportedContentProvider.md

注釈
----
