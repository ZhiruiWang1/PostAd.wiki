## Libraries (Gems)
Libraries (gems) are defined in the project under filename _Gemfile_.<br />

### clearance library
This is defined in Gemfile as
```
gem 'clearance'
```
<br />
Ruby's Clearance library allows the developer to restrict access to pages unless for example the user is logged in. This is an inbuilt clearance helper.<br />
See _app\controllers\posts_controller.rb_ as an example of where the code below is used.
![Alt text](https://github.com/rozar17/proj2/blob/master/img/clearanceBeforeAction.jpg?raw=true "Optional Title") <br />


### sqlite library
This is defined in Gemfile as
```
gem 'sqlite3'
```
<br />
Sqlite is a database that's built in to Ruby. <br />
Developers can change the configuration in Ruby to change to other databases. <br />

Tables are defined under the folder _db\migrate_. <br />
The files are executed when running _rakes db:migrate_. <br />
The order of the filename that gets executed is based on the timestamps. <br />
Once db:migrate is executed, _db\schema.rb_ is generated. <br />
Below are the tables used for PostAd. <br />

* <a href="https://github.com/ZhiruiWang1/PostAd/wiki/Libraries#users">users</a>
* <a href="https://github.com/ZhiruiWang1/PostAd/wiki/Libraries#posts">posts</a>
* <a href="https://github.com/ZhiruiWang1/PostAd/wiki/Libraries#comments">comments</a>
<br />
<br />



## <a href="#users"> Table _users_ as defined under _db\schema.rb_ </a>
  ```
  create_table "users", force: :cascade do |t|
    t.string "email", default: "", null: false
    t.string "encrypted_password", default: "", null: false
    t.string "reset_password_token"
    t.datetime "reset_password_sent_at"
    t.datetime "remember_created_at"
    t.integer "sign_in_count", default: 0, null: false
    t.datetime "current_sign_in_at"
    t.datetime "last_sign_in_at"
    t.string "current_sign_in_ip"
    t.string "last_sign_in_ip"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
    t.string "confirmation_token", limit: 128
    t.string "remember_token", limit: 128
    t.boolean "admin", default: false
    t.index ["email"], name: "index_users_on_email", unique: true
    t.index ["remember_token"], name: "index_users_on_remember_token"
    t.index ["reset_password_token"], name: "index_users_on_reset_password_token", unique: true
  end
  ```




## <a href="#posts"> Table _posts_ as defined under _db\schema.rb_ </a>
  ```
  create_table "posts", force: :cascade do |t|
    t.string "title"
    t.text "body"
    t.integer "user_id"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
    t.integer "lock_version", default: 0, null: false
    t.string "category"
    t.string "image_file_name"
    t.string "image_content_type"
    t.integer "image_file_size"
    t.datetime "image_updated_at"
    t.index ["user_id"], name: "index_posts_on_user_id"
  end
  ```



## <a href="#comments"> Table _comments_ as defined under _db\schema.rb_ </a>
  ```
  create_table "comments", force: :cascade do |t|
    t.string "username"
    t.text "body"
    t.integer "post_id"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
    t.integer "user_id"
    t.index ["post_id"], name: "index_comments_on_post_id"
    t.index ["user_id"], name: "index_comments_on_user_id"
  end
  ```
