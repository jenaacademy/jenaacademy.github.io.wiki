## 説明
6月第5週目(7月第1週目)の第4回講義「`Heroku に Django アプリケーションをデプロイ`」の手順になります


## 手順

### 1. Heroku アカウントの作成

『Heroku | Sign up』
(https://signup.heroku.com/ )


### 2. Heroku CLI のインストール

『The Heroku CLI | Heroku Dev Center』
(https://devcenter.heroku.com/articles/heroku-cli )

heroku Toolbeltのインストールが完了したら、ターミナルからherokuに下のコマンドでログインします。

```
heroku login
```
emailとpasswordを求められたら、heroku新規登録時のemailとpassword入力して下のブラウザに移動するので真ん中Log inをクリックすれば完了です。

これでheroku側の準備が整いました。


### 3. herokuにアプリを作成

Djangoを使用して作成したアプリケーションを、置く場所（herokuアプリ上）を作ります。

ターミナルで以下コマンドを実行しましょう。

```
$ heroku create アプリ名

# 例
$ heroku create ohno-django-first-app
```

を使用することで、自由に名前を決めることができます。

アプリが作成できたらheroku listコマンドで確認してみましょう。

```
$ heroku list
```


### 4. デプロイで必要なライブラリをインストール

Djangoには便利なライブラリdjango-herokuがあるのですが、今回は使用しません。（気になる方は調べてみてください）

django-herokuの代わりにwhitenoiseとgunicornをインストールします。

Djangoでは元来、本番環境で静的ファイルがサポートされていませんが、whitenoiseをインストールすることで解決してくれます。

```
# アプリ用フォルダを作成
# 例
$ mkdir ohno-django-first-app

# アプリ用フォルダ内に移動
# 例
$ cd ohno-django-first-app
```

ターミナルで下のコマンドを実行します。
gunicornは本番環境で使用するサーバーです。

```
pip install whitenoise gunicorn
```

これで必要なライブラリは揃いました。


### 5. 


### 6. 





## 参考記事

『Djangoで作る初めてのウェブアプリケーション（番外編）herokuデプロイ｜Taku｜note』
(https://note.com/takuya814/n/n209dd3c95496)

『DjangoアプリをHerokuにデプロイする方法 - Qiita』
(https://qiita.com/frosty/items/66f5dff8fc723387108c)

『ジャンゴ(django)プロジェクトをヘロク(Heroku)へアップロードする - ジャンゴ(django)プロジェクトを実際サービスで使うためヘロク(Heroku)サービスへアップロードしてウェブサービスを提供する方法について説明します。』
(https://dev-yakuza.posstree.com/django/heroku/)