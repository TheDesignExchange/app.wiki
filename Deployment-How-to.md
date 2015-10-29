### How to restart the dyno

```shell
heroku restart --app thedesignexchange-staging
```

### How to check the currently deployed commit

https://dashboard.heroku.com/pipelines/9007e28f-c55a-44b5-94d1-b3aced82fcc8

### How to reset the database

```shell
heroku pg:info --app thedesignexchange-staging  # to get DATABASE_NAME
heroku pg:reset DATABASE_NAME --app thedesignexchange-staging
heroku run --app thedesignexchange-staging rake db:schema:load db:migrate db:seed
```