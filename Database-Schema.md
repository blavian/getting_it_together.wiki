
## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null,primary key      |
| `user_name`       | string    | not null,unique           |
| `email`           | string    | not null, unique          |
| `hashed_password` | binary    | not null                  | 
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |       


+ index on  `user_name, unique: true`
+ Sequelize hasMany `Children`  association
  
<br>

## `children`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null,foreign key           |
| `first_name`      | string    | not null                       |
| `last_name`       | string    | not null                       |
| `age`             | numeric   |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |       


+ `user_id` references `Users`
+ Sequelize belongsTo `Users` association
+ Sequelize hasMany `Chores`  association
+ Sequelize belongsToMany `Classes` through `All_Classes` association

<br>

## `chores`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `description`     | string    | not null                       |
| `frequency`       | string    |                                |
| `child_id`        | string    | not null foreign key           |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |       


+ `child_id` references `Children`
+  Sequelize belongsTo `Children` association
  
  <br>

## `classes` 
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |  
| `start_time`      | datetime  | not null                       |
| ``end_time`       | datetime  | not null                       |
| `zoom_number`     | string    |                                |
| `zoom_url`        | string    |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |  

<br>

## `all_classes` (join table)
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `child_id`        | string    | not null, indexed, foreign key |  
| `class_id`        | string    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |  

+ `child_id` references `Children`
+ `class_id` references `Classes`
+ index on `child_id` and `class_id`


