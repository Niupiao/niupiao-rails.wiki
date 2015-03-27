```bash
heroku pg:reset --app niupiao-rails HEROKU_POSTGRESQL_TEAL --confirm niupiao-rails
heroku run rake db:migrate db:seed
```