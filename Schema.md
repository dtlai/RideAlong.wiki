User Model
| column name       | data type | details  |
|-------------------|-----------|----------|
| `username`        | string    | not null |
| `password_digest` | string    | not null |
| `email`           | string    |          |
| `f_name`          | string    |          |
| `l_name`          | string    |          |

Post Model
| column name | data type | details  |
|-------------|-----------|----------|
| `title`     | string    | not null |
| `start_loc` | string    | not null |
| `end_loc`   | string    |          |
| `trip_date` | datetime  |          |
| `price`     | integer   |          |
| `capacity`  | integer   |          |

