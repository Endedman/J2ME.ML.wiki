# Databases
JStore uses relational database, which have 3 tables: `apps`, `devs`, `apps_screenshots`.
## Table `apps`
_Have 15 rows._

* `id`: have unique number of app, which uses for accessing via web. Takes the value of number a type _INT_
* `app_name`: application name. Takes the value of text a type _TEXT_
* `dev_name`: developer's name. Takes the value of text a type _TEXT_
* `votes`: count of pros for app (In the future we set `votes_plus` and `votes_minus`). Takes the value of number a type _INT_
* `icon`: URL of a picture. Takes the value of text a type _VARCHAR_
* `banner`: URL of a advert banner. Takes the value of text a type _VARCHAR_