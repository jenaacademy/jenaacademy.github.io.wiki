## 説明
6月第5週目(7月第1週目)の第4回講義「`Heroku に Django アプリケーションをデプロイ`」の手順になります


## 手順

### 0. 事前準備 pip （または pip3） のインストール

pip （または pip3） をインストールしておいてください。

ターミナルにて、 `pip --version` （または `pip3 --version` ）でバージョンが表示されれば、インストールできてます。

```
$ pip3 --version                                                                                                                                              
pip 21.1.1 from /usr/local/lib/python3.9/site-packages/pip (python 3.9)
```

#### 【参考情報】

#### ▼ Windows
『Python pipでインストールする(Windows) | ITSakura』
(https://itsakura.com/python-pipinstall )

『pip: Python環境構築ガイド - python.jp』
(https://www.python.jp/install/windows/pip.html )

『windows10でpipが使えるようになるまで(python3.6) - Qiita』
(https://qiita.com/huushihi/items/c7f578bf51c0017c9076 )

『pip を Windows10(64bit版) ダウンロード＆インストール 手順 | WEPICKS!』
(https://wepicks.net/weplog-pip_win10/ )


#### ▼ Mac

『pip: Python環境構築ガイド - python.jp』
(https://www.python.jp/install/macos/pip.html )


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


### 4. デプロイで必要なサンプルアプリを clone し、必要なライブラリをインストール

Djangoには便利なライブラリ `django-heroku` があるのですが、今回は使用しません。（気になる方は調べてみてください）

`django-heroku` の代わりに `whitenoise` と `gunicorn` をインストールします。

Django では元来、本番環境で静的ファイルがサポートされていませんが、whitenoise をインストールすることで解決してくれます。

```
# サンプル Django アプリを自分の Github リポジトリに fork 

# fork 後 clone する
$ git clone https://github.com/HaraShun/sample-django.git

# アプリ用フォルダ内に移動
# 例
$ cd sample-django
```

ターミナルで下のコマンドを実行します。
gunicornは本番環境で使用するサーバーです。

```
pip install whitenoise gunicorn
```

これで必要なライブラリは揃いました。


### 5. デプロイに必要ファイルを作る

新たに作るファイルは、3つあります。

Procfile / runtime.txt / requirements.txt  

それぞれのファイルの作成場所とコードです。

#### Procfile
プロジェクトルートに作成します。使用するサーバーをherokuに知らせます。

Procfile
```
web: gunicorn プロジェクト名.wsgi --log-file -

# 例
web: gunicorn ohno-django-first-app.wsgi --log-file -
```

### runtime.txt

プロジェクトルートに作成します。アプリで使用しているpythonのバージョンをherokuに知らせます。
runtime.txt

```
python-3.7.6 (3.7.6は、あなたのpythonバージョン)
```


### requirements.txt

プロジェクトルートに作成します。herokuにどのライブラリを使用しているのか知らせるために使います。
requirements.txtはターミナルで下のように実行します。

```
pip freeze > requirements.txt
もしくは
pip3 freeze > requirements.txt
```

コマンドを実行するとrequirements.txtを自動で作成します。その中に、現在入っている仮想環境でインストールしたライブラリを記述してくれます。

これで必要になるファイルは以上です。


### 6. settings.pyの編集

これ以降の手順は、以下を参考に進める

『Djangoで作る初めてのウェブアプリケーション（番外編）herokuデプロイ｜Taku｜note』
(https://note.com/takuya814/n/n209dd3c95496#8gwmg )




## 参考記事

『Djangoで作る初めてのウェブアプリケーション（番外編）herokuデプロイ｜Taku｜note』
(https://note.com/takuya814/n/n209dd3c95496)

『DjangoアプリをHerokuにデプロイする方法 - Qiita』
(https://qiita.com/frosty/items/66f5dff8fc723387108c)

『ジャンゴ(django)プロジェクトをヘロク(Heroku)へアップロードする - ジャンゴ(django)プロジェクトを実際サービスで使うためヘロク(Heroku)サービスへアップロードしてウェブサービスを提供する方法について説明します。』
(https://dev-yakuza.posstree.com/django/heroku/)