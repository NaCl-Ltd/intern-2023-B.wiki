## 概要

ティーチング中に得た質問などから実装方法やアドバイスをここに記しておきます。

------------------------------------------------------------------------------
### rails routes
Rails Guide: https://railsguides.jp/routing.html

`$ rails routes` でroutingを確認できます。基本的にごみがいっぱいついてくるので`$ rails routes | grep user`のように`grep`と併用します。

```
$ docker-compose exec app rails routes | grep user
                                  signup GET    /signup(.:format)                                                                                 users#new
                          following_user GET    /users/:id/following(.:format)                                                                    users#following
                          followers_user GET    /users/:id/followers(.:format)                                                                    users#followers
                                   users GET    /users(.:format)                                                                                  users#index
                                         POST   /users(.:format)                                                                                  users#create
                                new_user GET    /users/new(.:format)                                                                              users#new
                               edit_user GET    /users/:id/edit(.:format)                                                                         users#edit
                                    user GET    /users/:id(.:format)                                                                              users#show
                                         PATCH  /users/:id(.:format)                                                                              users#update
                                         PUT    /users/:id(.:format)                                                                              users#update
                                         DELETE /users/:id(.:format)                                                                              users#destroy
```

#### routesの見方
```
followers_user GET    /users/:id/followers(.:format)                                                                    users#followers
```

* followers_user: pathの名前です。followers_user_pathやfollowers_user_urlのようにして基本的に使います。pathを生成します。
* GET: リクエストメソッドです。
* /user/:id/followers(.:format): pathです。
* users#followers: <コントローラ名>#<アクション名>で対応しています。

#### routingの書き方(resourceful)
app/config/routes.rbに記述します。

```
  resources :users, only [:index] do  # resources :<コントローラ名>(, only [基本的なアクション] do)
    member do                         # member or collection
      get :following, :followers      # <request method> :<メソッド名>
    end
  end
```

* 基本的なアクション: new, create, edit, update, show, destroy
* member: idをパラメータに渡す。
* collection: idをパラメータに渡さない。
* request method: get, post, delete, patch, put

### migrate
Rails Guide: https://railsguides.jp/active_record_migrations.html

DBに変更を加えます。

#### migrateの作成
```
$ rails g migration <migration名>
```
注: dockerを使用している場合は、`rails g `したファイルの所有者が`root:root`になっている可能性があります。その場合は以下を実行して権限を編集します。

```
$ chown -R <Rails user/group> db/migrate 
```

例: 以下の場合、<Rails user/group>は1000:1000
```
$ docker-compose exec app ls -l db/migrate
total 40
-rw-rw-r-- 1 1000 1000  174 Aug 25 13:58 20221011085000_create_users.rb
-rw-rw-r-- 1 1000 1000  124 Aug 25 13:58 20221011090450_add_index_to_users_email.rb
-rw-rw-r-- 1 1000 1000  134 Aug 25 13:58 20221011090918_add_password_digest_to_users.rb
-rw-rw-r-- 1 1000 1000  134 Aug 25 13:58 20221013025620_add_remember_digest_to_users.rb
-rw-rw-r-- 1 1000 1000  132 Aug 25 13:58 20221013075131_add_admin_to_users.rb
-rw-rw-r-- 1 1000 1000  240 Aug 25 13:58 20221014011618_add_activation_to_users.rb
-rw-rw-r-- 1 1000 1000  171 Aug 25 13:58 20221014065340_add_reset_to_users.rb
-rw-rw-r-- 1 1000 1000  271 Aug 25 13:58 20221014075925_create_microposts.rb
-rw-rw-r-- 1 1000 1000 2195 Aug 25 13:58 20221014090340_create_active_storage_tables.active_storage.rb
-rw-rw-r-- 1 1000 1000  364 Aug 25 13:58 20221017075505_create_relationships.rb
```

#### migrateの書き方
```
# テーブルを作成する場合の例
  def change
    create_table :products do |t|
      t.string :name
      t.text :description

      t.timestamps
    end
  end
```

```
# カラム追加
  def change
    add_column :products, :part_number, :string
  end
```

#### migrateの実行
```
$ rails db:migrate
```

#### migrateの取り消し
```
$ rails db:migrate:down VERSION=<バージョン>
```

バージョンは`$ rails db:migrate:status`で表示されているバージョン番号を選ぶ。以下で言うMigration ID

```
$ docker-compose exec app rails db:migrate:status

database: db/development.sqlite3

 Status   Migration ID    Migration Name
--------------------------------------------------
   up     20221011085000  Create users
   up     20221011090450  Add index to users email
   up     20221011090918  Add password digest to users
   up     20221013025620  Add remember digest to users
   up     20221013075131  Add admin to users
   up     20221014011618  Add activation to users
   up     20221014065340  Add reset to users
   up     20221014075925  Create microposts
   up     20221014090340  Create active storage tablesactive storage
   up     20221017075505  Create relationships
```

### Parameter
フォームで入力した内容をcontrollerに渡すとき、Parameterという形で送られてきます。

#### Parameterの取得
`params`という変数にパラメータは格納され、基本的にcontrollerで参照します。
`params`はHashのような形をとっているため、`params[:id]`のようにして具体的な値を参照します。

#### Strong Parameter
`params`をそのまま渡すと、悪意あるリクエストが意図しないParameterを渡すことで想定していない値を参照してしまうことがあります。それを防ぐために、Strong Parameter という概念があります。
Strong ParameterはParameterで渡す値を制限することができます。

```
# 以下のようなParameterを取得したい場合
Params: { micropost: {content: "Example Post.", image: "content.png"} }
```

controllerのprivateメソッドに以下を指定します。
```
private

def micropost_params
  params.require(:micropost).permit(:content, :image)
end
```

Parameterの取り出しは以下のように行います。変数contentにパラメータを入れる場合。
```
content = micropost_params[:content]
```

### 命名規則
参考: https://techracho.bpsinc.jp/hachi8833/2017_02_13/35364

Ruby・Rails は
* 変数・メソッド・シンボル名は小文字・_を使用して命名します。これをスネークケースといいます。例: `:what_is_that`
* クラス名・モジュール名は単語の先頭を大文字その他を小文字で命名します。これをキャメルケースといいます。例: `WhatIsThat`
* 定数は大文字・_を使用して命名します。これをスクリーミングスネークケースといいます。例: `WHAT_IS_THAT`

#### Zeitwerk
Rails Guide: http://railman.net/railsguides/6.1/autoloading_and_reloading_constants.html

Railsにおいてファイル名とトップレベルの定数名は一致が必要です。例えば、`app/models/user.rb`を作ったならば、そこのトップレベルの定数名は`User`である必要があります。すなわち、`app/model/user.rb`には`class User`といった定義しなければならないということです。

### コールバック
Rails Guide: https://railsguides.jp/active_record_callbacks.html

コールバックとは、オブジェクトのライフサイクル期間における特定の瞬間に呼び出されるメソッドのことです。コールバックを利用することで、Active Recordオブジェクトが作成・保存・更新・削除・検証・データベースからの読み込み、などのイベント発生時に常に実行されるコードを書けるようになります。

例えばこういった使い方をします
```
def show
  @user = User.find(params[:id])
end

def edit
  @user = User.find(params[:id])
end

def update
  @user = User.find(params[:id])
  @user.update(update_params)
end
```

↓

```
# set_userメソッドがshow, edit, udpateメソッドが呼ばれる直前に実行される
before_action :set_user, only: %i[show edit update]

def show
end

def edit
end

def update
  @user.update(update_params)
end

private 

def set_user
  @user = User.find(params[:id])
end
```

ほかにもいろいろなタイミングで処理が追加できるので暇があったら調べてみてください。