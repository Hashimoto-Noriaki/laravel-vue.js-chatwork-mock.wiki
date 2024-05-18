# postsテーブル作成
```
 php artisan make:migration create_posts_table --create=posts
```
# postモデル作成
```
 php artisan make:model Post
```

# postシーダー作成
```
 php artisan make:seeder PostsTableSeeder
```
# マイグレーション実行

```
php artisan migrate
```