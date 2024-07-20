API =>Application Programming Interface

簡単に言えば、情報をネット上で管理すること。

API自体をどうこうすることは少ないが、ネット上にて情報の管理をする役割があることを知っているだけでよい。

APIは技術をつなげる役割もある。

また、自分だけでは用意できなかったものを用意することが可能に。

APIは「考え方」にもなるので、一種の企画選定に使われることがあるそう。

いろんなところにAPIは存在するので調べてみると良い。

API=>HTTPによって「ほとんど」できている。(ほとんどなのでたまに違うものも。)

Unityは「いろんなことができる」あまり、使えきれないというのが現実。

なので「外の世界」を知って、その技術をUnityに連携して使うことが良い。

ネットワークでは「情報の管理」がされているのが基本。

サーバ上では、それぞれのクライアントにつながるように「接続」をしている。

本来はサーバは「javascript」で使用されている。

HTTP=>リクエストを飛ばすことで、サーバに開かせることが可能。

HTTPはサーバから結果をもらうが、「失敗=>エラー」と「成功=>検索結果」のようになっているのでちょっと独特。

Getリクエスト=>Space上からも確認可能。

Postリクエスト=>Web上では確認が不可能。

UnityWebRequest.Get(urlGitHub)=>urlGitHubの中のHTTP リクエスト(URL)を取得することが可能に。

using System.Text;

//今回の Encoding のための参照のために追加されています。

UnityWebRequest request = new UnityWebRequest(urlGitHub, "POST");

//HTTP リクエストする(POST メソッド) UnityWebRequest を呼び出し

//アクセスする URL は変数 urlGitHub で設定

byte[] bodyRaw = Encoding.UTF8.GetBytes("dummy");

//空ではやりとりできないので、今回は仮の dummy 文字を用意

request.uploadHandler = new UploadHandlerRaw(bodyRaw);

//アップロード（Unity→サーバ）のハンドラを作成

request.downloadHandler = new DownloadHandlerBuffer();

//ダウンロード（サーバ→Unity）のハンドラを作成

//リクエスト後の結果待ちの処理は GET リクエストの時と同じ

Getはあまりやらない方がいいが、Postは行うことが多い。

Getを行う際、Keyを作ることで通常では閲覧をすることができないがpublicではあるので参照(Post)することができるような状況にすることが可能。

Unity上で行うと時間がかかるものをサーバ上で行うことで見やすさや実行時のラグなどを減らすことが可能。

ネットワーク上では、計算を伴う要素はUnityで編集を行うとマズイ。

その場合、サーバ上で行えばすぐに行うことが可能になる。

デバッグログを行う際にUnityで行うと二度手間となるが、サーバ上で行えばデバッグログの返信自体が共有されるのでやりやすい。

VR(XR)開発を行う際、デバッグは現実の物を見ないと確認しずらい物。

そんな時、サーバ上に[温度]や[エラー]を送ることで、「いつどんな時にどんな状態になったか」をリアルに確認することが可能に。

サーバのSDKを使用することもあるが、多少の理解をする必要がある。

Webで行っているため、型がふわふわしていて決まっていない場合もあり得るので大分危険。

msgでは一時的なデータの保持のため、保存は不可能だがflowでは保存をすることが可能。

stringでもintでも保存は可能になっている。

UnityWebRequestTexture.GetTexture(urlGitHub);これで、UnityにWeb上の画像を取得してTexture型に収納する。
































































































