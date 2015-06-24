## デプロイ
```
git push heroku master
```

## マイグレーション
```
heroku run rake db:migrate
```

### DB初期化
```
heroku pg:reset DATABASE
```

## APPをブラウザで表示する
```
heroku open
```