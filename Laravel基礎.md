### ルーティング

```web.php
Route::post('signup','Auth\RegisterController@register')->name('signup.post');
 ```
```->name() はルーティングを命名して、ルーティングを呼び出しやすくする。```

### 名前空間