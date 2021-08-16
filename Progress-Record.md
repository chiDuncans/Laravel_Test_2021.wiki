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

