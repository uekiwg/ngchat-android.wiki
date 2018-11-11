[ngchat](https://github.com/uekiwg/ngchat/wiki) と連携するAndroidアプリ 

* Android プロジェクトに Firebase を追加  
1. [ツール] > [Firebase] をクリックし、[Assistant] 画面を開く。
2. リストにある機能のいずれかをクリックして詳細を表示（例: Analytics）してから、チュートリアル リンクをクリック  （例: Analytics イベントを記録する）。  
3. [Firebase へ接続] ボタンをクリックして Firebase に接続し、必要なコードをアプリに追加。  
4. Firebaseのコンソール上で、Project Overview ＋アプリを追加し、
　Androidアプリを追加し、google-services.json をダウンロードし、Android Projectのルートフォルダへ配置  

* Google認証を使うには証明書フィンガープリントの設定が必要  
`keytool -list -v -keystore "%USERPROFILE%\.android\debug.keystore" -alias androiddebugkey -storepass android -keypass android`