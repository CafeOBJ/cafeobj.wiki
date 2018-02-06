Call to SSLCertificateSocketFactory.getInsecure() (SSLCertificateSocketFactoryGetInsecure)
==========================================================================================

警告されている問題点
--------------------

HTTPSなどの暗号化通信において通信相手(サーバー)が想定通りの相手かどうかを確認していないため、第三者により通信内容を盗聴されたり、改ざんされるリスクがあります。

> `SSLCertificateSocketFactory.getInseture()`で取得される`SocketFactory`はセキュリティチェック(証明書やホスト名の検証)を行わない`SSLSocket`を生成するため、Lintはこれに対して警告を出力しています。

対策のポイント
--------------

HTTPSなどSSL/TLSを用いて通信を行う場合は、通信内容の盗聴や改ざんを防止するため、必ず証明書やホスト名の検証を行ってください。

- HTTPS通信の場合は、原則としてデフォルトの実装を使用する
- SSL/TLS通信を直接行う場合は、セキュリティチェックが有効なインスタンスを使用する

対策の具体例
------------

### HTTPS通信をデフォルトの設定で行う

`HttpsURLConnection`クラスはデフォルトでセキュリティチェックが有効なため、そのまま使用することで安全な通信が可能になります。
> 内部でセキュリティチェックが有効な`SocketFactory`および`Socket`を使用して通信を行います。

```java
    import android.net.SSLCertificateSocketFactory;
    import javax.net.ssl.HttpsURLConnection;

    public class SSLCertificateSocketFactoryExample {
        public void good() {
              try {
                  URL url = new URL("https://example.com/");
                  HttpsURLConnection conn = (HttpsURLConnection)url.openConnection();
              } catch (...) {
              }
        }
    }
```

### TLS (SSL)通信を直接行う場合は、セキュリティチェックが有効なインスタンスを使用する

直接`SSLSocket`を用いて通信を行う必要のある場合は、`getDefault()`によって取得される`SSLCertificateSocketFactory`を使用してください。これで得られる`SocketFactory`はセキュリティチェックが有効となったSocketを生成します。下にその例を示します。

```java
    import android.net.SSLCertificateSocketFactory;

    public class SSLCertificateSocketFactoryExample {
        public void good() {
            SSLCertificateSocketFactory sf = (SSLCertificateSocketFactory)SSLCertificateSocketFactory.getDefault(0);
            sf.createSocket("example.com", 443);
                :
        }
    }
```

> 上の例で示したコードではSocketを生成するメソッド`createSocket()`の第一引数にホスト名を指定しており、この場合は接続先のホスト名の検証が行われます。ただし、接続先InetAddress(IPアドレス)を指定するとホスト名の検証を行わないSocketが生成されます。そのため通信相手を正しく検証することができません。その場合はホスト名の検証を別途実施する必要があります。これについては [「Insecure call to SSLCertificateSocketFactory.createSocket()」][1]の項を参照してください。

不適切な例
----------

### `getInsecure()`で取得したセキュリティチェックが無効なsocketFactoryをデフォルトの設定として使用する

下の例のように`setDefaultSSLSocketFactory()`によって、SSLSocketFactoryとして`SSLCertificateSocketFactory.getInsecure()`を設定すると、証明書の検証が無効になったものがデフォルトとなります。この場合ホスト名の検証は有効なままですが、ホスト名は簡単に偽ることができるため非常に危険な状態となることに変わりありません。

```java
import android.net.SSLCertificateSocketFactory;
import javax.net.ssl.HttpsURLConnection;

public class SSLCertificateSocketFactoryExample {
    public void bad() {
        HttpsURLConnection.setDefaultSSLSocketFactory(
                SSLCertificateSocketFactory.getInsecure(0,null));
        try {
             URL url = new URL("https://example.com/");
             HttpsURLConnection conn = (HttpsURLConnection)url.openConnection();
        } catch (...) {
    }
}
```

デバッグ時など、事情により正式なサーバーを用いたHTTPS接続ができない場合にセキュリティチェックを無効とすることがありますが、リリース時に誤ってその設定が引き継がれることが良く見受けられます。これを避けるためには、試験用のサーバーに正式な証明書を用意するのが最も良いのですが、やむを得ずプライベート証明書を使わねばならない場合でもセキュリティチェックを無効にすることはせず、そのような状況における試験用の認証局を設定するなどの方法をとるようにしてください。

> Android 7.0(API 24)以降ではNetwork Security Configurationによってデバッグ時にプライベート証明書を使う場合の設定を行うことができます。詳細については外部リンクに掲載した[「デバッグ時に証明書を持たない相手とTLS/SSL通信を行うための安全な設定方法の解説」](https://developer.android.com/training/articles/security-config.html)を参照してください。また[「Security with HTTPS and SSL | Android Developers」](https://developer.android.com/training/articles/security-ssl.html)にはHTTPSやSSLを用いた通信を行う際にセキュリティ上考慮すべき事柄が解説されています。合わせて参考にしてください。

Lint は`getInsecure()`の呼び出しを検知すると無条件に(使用の有無に関わらず)次の警告メッセージを出力します。

- Lint結果(Warning)  
     Use of SSLCertificateSocketFactory.getInsevcure() can cause insecure network traffic due to trusting arbitrary TLS/SSL certificates presented by peers

外部リンク
----------

-  [SSLCertificateSocketFactory | Android Developers](https://developer.android.com/reference/android/net/SSLCertificateSocketFactory.html)
-  [デバッグ時に証明書を持たない相手とTLS/SSL通信を行うための安全な設定方法の解説(Android 7.0(API 24)以降)](https://developer.android.com/training/articles/security-config.html)
-  [Security with HTTPS and SSL | Android Developers](https://developer.android.com/training/articles/security-ssl.html)

[1]:SSLCertificateSocketFactoryCreateSocket.md

注釈
----
