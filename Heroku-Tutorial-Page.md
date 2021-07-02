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

▼ ダッシュボード画面にアクセスし、いまは何も無いことを確認しましょう  
https://dashboard.heroku.com/apps

### 3. herokuにアプリを作成

以降は ↓ の手順を参考に Python アプリをデプロイしていきます

『Heroku スターターガイド (Python) | Heroku Dev Center』  
(https://devcenter.heroku.com/ja/articles/getting-started-with-python#-3 )


## 参考記事

『Djangoで作る初めてのウェブアプリケーション（番外編）herokuデプロイ｜Taku｜note』  
(https://note.com/takuya814/n/n209dd3c95496)

『DjangoアプリをHerokuにデプロイする方法 - Qiita』  
(https://qiita.com/frosty/items/66f5dff8fc723387108c)

『ジャンゴ(django)プロジェクトをヘロク(Heroku)へアップロードする - ジャンゴ(django)プロジェクトを実際サービスで使うためヘロク(Heroku)サービスへアップロードしてウェブサービスを提供する方法について説明します。』  
(https://dev-yakuza.posstree.com/django/heroku/)