08/15/2021: 
* Connected MySQL 

* compliled
`npm run dev` 

* Added the authentication feature.

`php artisan ui:auth`

Reference:

https://stackoverflow.com/questions/65107462/laravel-8-x-how-to-generate-auth-files-scaffolding-in-the-absence-of-makeauth

Reference in Japanese: 

https://www.youtube.com/watch?v=4iE2vGKImfQ

* Created a new database, "laravel_test_2021". Then create pre-cooked tables.

`$ php artisan migrate`

`Migration table created successfully.`

`Migrating: 2014_10_12_000000_create_users_table`

`Migrated:  2014_10_12_000000_create_users_table (92.57ms)`

`Migrating: 2014_10_12_100000_create_password_resets_table`

`Migrated:  2014_10_12_100000_create_password_resets_table (59.96ms)`

`Migrating: 2019_08_19_000000_create_failed_jobs_table`

`Migrated:  2019_08_19_000000_create_failed_jobs_table (35.59ms)`


Created Tables:
failed_jobs
password_resets
users
 
08/16/2021:
* Added testStatusCode function under tests\Feature\HomeTest.php
Reference: PHPフレームワークLaravel Webアプリケーション開発 バージョン8.x対応 Kindle Edition
by 竹澤有貴, 栗生和明, 新原雅司, 大村創太郎
https://www.amazon.co.jp/gp/product/B096ZSB658/ref=ppx_yo_dt_b_d_asin_title_o00?ie=UTF8&psc=1

To create a test file, run the command below. *HomeTest is the name of the test file you want to create.

``$ php artisan make:test HomeTest``

To run the test file, specify the file name of the test you want to run.

`$ php artisan test tests/Feature/HomeTest.php`



Start from Page 42
