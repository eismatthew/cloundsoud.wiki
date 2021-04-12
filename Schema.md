# **`USERS`**

| column name     	| datatype 	| details                   	|
|-----------------	|----------	|---------------------------	|
| `id`              	| integer  	| not null, primary key     	|
| `username`        	| string   	| not null, indexed, unique 	|
| `email`      	        | string	| not null, indexed, unique     |
| `password_digest` 	| string   	| not null                  	|
| `session_token`   	| string   	| not null, indexed, unique 	|
| `created_at`      	| datetime 	| not null                  	|
| `updated_at`      	| datetime 	| not null                  	|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

# **`TRACKS`**

| column name     	| datatype 	| details                   	|
|-----------------	|----------	|---------------------------	|
| `id`              	| integer  	| not null, primary key     	|
| `title`    	        | string   	| not null	                |
| `description`      	| string   	|                               |
| `plays`       	| integer 	| default: 0                    |
| `artist_id`	        | integer  	| not null, indexed, foreign key|
| `created_at`      	| datetime 	| not null                  	|
| `updated_at`      	| datetime 	| not null                  	|

* artist_id references `users`
* index on `artist_id`

# **`LIKES`**

| column name 	| datatype 	| details                        	|
|-------------	|----------	|--------------------------------	|
| `id`         	| integer  	| not null, primary key          	|
| `user_id`    	| integer  	| not null, indexed, foreign key 	|
| `track_id`   	| integer  	| not null, indexed, foreign key 	|
| `created_at`  | datetime 	| not null                       	|
| `updated_at` 	| datetime 	| not null                       	|


* `user_id` references `users`
* `track_id` references `tracks`
* index on `[:track_id, :user_id], unique: true`


# **`COMMENTS`**

| column name 	| datatype 	| details                        	|
|-------------	|----------	|--------------------------------	|
| `id`         	| integer  	| not null, primary key          	|
| `body`   	| string 	| not null	                        |
| `user_id`    	| integer  	| not null, indexed, foreign key 	|
| `track_id`    | integer  	| not null, indexed, foreign key 	|
| `created_at` 	| datetime 	| not null                       	|
| `updated_at` 	| datetime 	| not null                       	|

* `user_id` references `users`
* `track_id` references `tracks`