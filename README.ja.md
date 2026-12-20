<p align="center"><a href="README.zh-CN.md">简体中文</a>　·　<strong>日本語</strong>　·　<a href="README.md">English</a></p>

![FlaShop · レシートを手にした買い物袋](.github/cover.png)

**FlaShop** は、管理画面で登録した商品が JSON で返ってくるまでの流れを学べる小さなオンラインショップです。カテゴリを作って商品を追加し、Flask が SQLite からどんなデータを読み出すか確認できます

アプリはローカル環境で動作します。管理画面はサーバー側でテンプレートから生成し、ユーザー登録やログインの API は JSON を返します

## 商品を登録して読み出す

Python 3.12 を使い、リポジトリのルートディレクトリで実行します

```sh
python -m pip install -r requirements.txt
python shop/manage.py init
python shop/manage.py admin
python shop/run.py
```

`http://127.0.0.1:5000/admin/login` を開き、コマンドラインで作成した管理者アカウントでログインします。カテゴリを作成して商品を登録したら、`/api/products` にアクセスして商品一覧を確認します

管理画面からフォームを送信すると、対応するルートの処理で入力内容を検証し、ORM を通じてデータベースに保存します。保存後は一覧ページに移動します

ログイン時にはパスワードのハッシュ値を照合し、セッションを作成します。一般ユーザーと管理者はセッション識別子で区別します。プロフィールを取得できるのは、ログイン中のユーザー本人の分だけです

## ファイルと役割

| 場所 | 役割 |
| --- | --- |
| `shop/run.py` | ローカルサーバーの起動 |
| `shop/manage.py` | データベースの初期化、管理者の作成、ルート一覧の表示 |
| `shop/config.py` | データベース、セッション、アップロード先、環境変数の設定 |
| `shop/flask_online_store/__init__.py` | アプリケーションの生成、拡張機能と Blueprint の登録 |
| `shop/flask_online_store/models/` | ユーザー、管理者、カテゴリ、商品とそれらの関連を表すモデル |
| `shop/flask_online_store/views/admin/` | 管理者のログインとカテゴリ・商品ページのリクエスト処理 |
| `shop/flask_online_store/views/api/` | アカウントと商品一覧の API |
| `shop/flask_online_store/forms/` | フォームの入力項目と検証ルール |
| `shop/flask_online_store/templates/` と `static/` | ページのテンプレート、スタイル、ブラウザで動作するスクリプト |
| `shop/flask_online_store/utils/` | パスワードのハッシュ化、ファイル処理、テンプレート用の補助関数 |
| `tests/test_shop.py` | アカウント間のアクセス制限、カテゴリの作成、商品の登録と取得をテスト |

接続先のデータベースは `SHOP_DATABASE_URL` で変更できます。再起動後も同じセッション用の秘密鍵を使うには `SHOP_SECRET_KEY` を設定します。設定しない場合は、起動のたびに一時的な鍵が生成されます

テストは `python -m unittest discover -s tests -v` で実行できます

注文、決済、ユーザー管理の機能は未完成です。このプロジェクトはローカルでの学習用に [sunhuachuang/flask-online-store](https://github.com/sunhuachuang/flask-online-store) をもとに作成し、元の [MIT ライセンス](LICENSE) を引き継いでいます

<p align="right"><a href="https://github.com/Flapflops3"><img src="./.github/flapflops-signature.png" width="128" alt="Flapflops"></a></p>
