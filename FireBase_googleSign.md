FireBaseのgoogleSign連携

FireBaseのgoogleSign連携のやり方（ApiException12500でハマりまくったので）</br>
https://www.it-swarm-ja.tech/ja/android/comgoogleandroidgmscommonapiapiexception：12500/807023360/</br>
↑にある情報は全て試した。</br>

まずやった事</br>

手順　</br>
https://console.developers.google.com/apis/dashboard?project=unerry-pj-joyfull-dev</br>
にて</br>
・googleApiConsoleにて、APIとサービスの有効化でFitness APIを追加</br>
・認証情報にてOAuth 2.0 クライアントIDを追加（Android）SHA1のフィンガープリントを設定</br>
↑を行って、</br>
ACTIVITY_RECOGNITIONのpermissionを追加</br>
して、必要なコードを挿入すれば、連携できる</br>
https://github.com/android/fit-samples/tree/master/StepCounterKotlin</br>
上記にサンプルコードがある。</br>

↑を試してみて、無事連携できる事が判明。</br>

・ACTIVITY_RECOGNITIONのpermissionのパーミションは、ジョイフルでは必要ない。</br>
・↑上記の手順が、googleSignInを直接使う場合の手法で、ジョイフルは、FireBaseを経由しているので、これではNG</br>

次に試した事</br>
FirebaseのAuthenticationのサンプルをみて、実装。</br>
SHA1を入れ込んだ後、google-services.jsonは、画面によって、更新される時とされない時があるので、SHAIが埋め込まれているかを確認</br>
googleAPIConsol側ではSHA1を新たに設定する必要はない。</br>
（FireBaseが連携しているからFireBase側が自動的にOAuth 2.0 クライアント IDを作成する）</br>

val gso = GoogleSignInOptions.Builder(GoogleSignInOptions.DEFAULT_SIGN_IN)</br>
					.requestIdToken(getString(R.string.default_web_client_id))</br>
					.requestEmail()</br>
					.build()</br>
  requestIdTokenに入れ込む値は、OAuth 2.0 クライアント ID内のweb_client_id。</br>
  この設定をやっても、ApiException12500で認証通らず...</br>
  
  デバッグ用には、SHA1のフィンガープリントに、debug.keystoreを使っているので、</br>
cd ~/.android/で、debug.keystore.lock　debug.keystoreを削除した。</br>
  で、AndroidStudioで、buildすると、新しいdebug.keystore.lock　debug.keystoreが自動的に生成されるので、</br>
  それを使って、SHA1フィンガープリントをFireBaseのAndroidアプリに設定したところ、無事、認証が通り、歩数取得が成功がした。</br>