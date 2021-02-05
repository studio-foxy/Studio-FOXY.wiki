FireBaseのgoogleSignを使いgoogleFitに連携する

FireBaseのgoogleSign連携のやり方（ApiException12500でハマりまくったので）  

はじめにやった事。googleSignとgoogleFitを探る。  
   
https://github.com/android/fit-samples/tree/master/StepCounterKotlin  
上記のサンプルコードを使い、googleSignをして歩数を取得すること。  

・googleApiConsoleにて、APIとサービスの有効化でFitness APIを追加  
・認証情報にてOAuth 2.0 クライアントIDを追加（Android）SHA1のフィンガープリントを設定  

↑を行って、  
ACTIVITY_RECOGNITIONのpermissionを追加  
して、必要なコードを挿入すれば、連携できた。

次に考えた事  

・ACTIVITY_RECOGNITIONのpermissionのパーミションは、今回のアプリでは必要ない。  
・↑上記の手順はgoogleSignInを直接使う場合の手法で、今回のアプリは、FireBaseを経由しているので、これではNG  

次に試した事  

FirebaseのAuthenticationのサンプルをみて、実装。    
が、ApiException12500だったり、ApiException10というエラーでgoogleSignできず...    

Firebase側のandroidアプリ設定にSHA1を挿入する。   
SHA1が挿入されると、google-services.jsonが自動的に新しいものに更新されるので、   
そのgoogle-services.jsonをプロジェクトの該当箇所に設置   
FirebaseのAuthenticationで、googleを有効にする。   

気づいた事  
SHA1を入れ込んだ後、google-services.jsonは、  
画面によって、更新される時とされない時があるので、SHA1が埋め込まれているかを確認した方がいい。   
埋め込まれている場合   
> "oauth_client": [  
>         {  
>           "client_id": "168146608005-qbds0os63d5fbb06a6ejdnhs14va2ubu.apps.googleusercontent.com",  
>           "client_type": 1,  
>           "android_info": {  
>             "package_name": "(ここは、該当アプリのパッケージ名を挿入）",  
>             "certificate_hash": "fe777e61ca90b6fefa6c52536f83f090cde515df"  
>           }  
>         },  
>         {  
>           "client_id": "168146608005-klo8j03cvtr8ilkp4l0hr9hgqsts0jlf.apps.googleusercontent.com",  
>           "client_type": 3  
>         }  
>       ],  
上記のようになる。（certificate_hashにSHA1が埋め込まれる）    

googleAPIConsol側では「OAuth2.0クライアントID」を新たに設定する必要はない。    
（FireBaseが連携していてFireBase側が自動的にOAuth 2.0クライアントIDを作成する） 

   
![スクリーンショット 2021-01-23 午後0 20 08](https://user-images.githubusercontent.com/8637088/105568016-ad9b6380-5d79-11eb-92a9-def28e127557.png)

googleAPIConsol側で、OAuthの同意画面を作成、アプリの設定をする。    
・サポートメールアドレス    
・アプリケーションのホームページ    
・プライバシポリシーへのリンク    
・アプリの利用規約へのリンク    
の入力欄があるので、あらかじめ設定したものを入力    

スコープを設定    
./auth/fitness.activity.read    
を今回は使用    

テスト段階では、テストユーザーだけが利用できるよう。    
アプリを公開するには、承認が必要なようなので、事前に承認を依頼した方がいい。    
追記：    
テストユーザーを登録しても、yuko.fukaya@unerry.co.jpでしかログインできず...    
アプリを公開のステータスにしたら、他のアカウントでもログインできるようになった。    
アプリステータスは現在は、確認を準備するになっている。        
googleのドキュメントによると、andorid10以上は    
ACTIVITY_RECOGNITIONを入れろ！と言っているが、入れなくても歩数取得が可能になっている...    
が、今回はとりあえず、挿入の方向。    

サインイン方法    
1:---------    
fun GoogleSignIn_requestPermissions(){    
		GoogleSignIn.requestPermissions(    
				this,    
				RequestCode.REQUEST_GOOGLESIGNIN,    
				GoogleSignIn.getLastSignedInAccount(this),    
				fitnessOptions    
		)    
	}    

2:-----------    
fun FireBaseGoogleSignIn(){    
		val gso = GoogleSignInOptions.Builder(GoogleSignInOptions.DEFAULT_SIGN_IN)    
				.requestIdToken(getString(R.string.default_web_client_id))    
				.build()    
		var googleSignInClient: GoogleSignInClient    
		googleSignInClient = GoogleSignIn.getClient(this, gso)    
		val signInIntent = googleSignInClient.signInIntent    
		startActivityForResult(signInIntent, RequestCode.REQUEST_GOOGLESIGNIN)    
	}    
↑上記、どちらの方法でも、ログインできる。    

ハマりどころ。    

requestIdTokenに入れ込む値は、OAuth 2.0 クライアント ID内のweb_client_id。  
この設定をやっても、ApiException12500で認証通らず...  
https://www.it-swarm-ja.tech/ja/android/comgoogleandroidgmscommonapiapiexception：12500/807023360/  
↑にある情報は全て試した。  

で、SHA1がやはり怪しいと思い...  
デバッグ用には、SHA1のフィンガープリントに、debug.keystoreを使っているので、  
cd ~/.android/で、debug.keystore.lock　debug.keystoreを削除した。  
で、AndroidStudioで、buildすると、新しいdebug.keystore.lock　debug.keystoreが自動的に生成されるので、  
それを使って、SHA1フィンガープリントをFireBaseのAndroidアプリに設定したところ、無事、認証が通り、歩数取得が成功した。  