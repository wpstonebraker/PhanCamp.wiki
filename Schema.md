## Users Table
| column          | datatype | details          |
|-----------------|---------|------------------|
| ```id```     | integer | not null, primary key |
| ```username```        | string  | not null, unique |
| ```password_digest``` | string  | not null         |
| ```session_token```   | string  | not null, unique |
| ```email```           | string  | not null, unique |
| ```is_artist?```      | boolean | not null, default: true |
| ```artist_name```     | string  |                  |
| ```language```        | string  | not null, dropdown         |
| ```location```        | string  |                  |
| ```genre```           | string  | dropdown         |
| ```about```  | text |  |
| ```personal_url``` | url | |
| ```created_at``` | datetime | not null |
| ```updated_at ``` | datetime | not null |

* ```add_index``` on ```username, unique: true```
* ```add_index``` on ```email, unique: true```
* ```add_index``` on ```session_token, unique: true```
* ```add_index``` on ```artist_name```
* ```user has_many albums```
* `has_many genres, as: genreable`

## Albums table
| column       | datatype | details            |
|--------------|---------|--------------------|
| ```id```     | integer | not null, primary key |
| ```title```       | string  | not null           |
| ```genre```       | string  | not null, dropdown |
| ```release_date``` | date    | not null           |
| ```price```        | integer | default 0          |
| ```artist_id```    | integer | not null, unique   |
| ```description```  | text    |                    |
| ```credits``` | text | not null |
| ```is_live?``` | boolean | not null |
| ```created_at``` | datetime | not null |
| ```updated_at ``` | datetime | not null |

* ```add_index``` on ```artist_id, unique: true```
* price defaults to 0, displays as FREE
* associated with users table through artist_id
* ```album belongs_to an artist_id```
* ```album has_many tracks```
* associated album art through ActiveStorage
* `has_many genres, as: genreable`

## Tracks table
| column      | datatype | details          |
|-------------|---------|------------------|
| ```id```     | integer | not null, primary key |
| ```track_name```  | string  | not null         |
| ```track_num```    | integer | not null   |
| ```price``` | integer | default 0 |
| ```album_id```    | integer | not null         |
| ```created_at``` | datetime | not null |
| ```updated_at ``` | datetime | not null |

* ```add_index``` on ```album_id```
* ```track belongs_to an album```
* `has_many genres, as: genreable`

### Genres table
| column       | datatype | details               |
|--------------|----------|-----------------------|
| `id`         | integer  | not null, primary key |
| `genre`      | string   | not null, unique      |
| `created_at` | datetime | not null              |
| `updated_at` | datetime | not null |

### Genre-joins table
| column       | datatype | details               |
|--------------|----------|-----------------------|
| `id` | integer | not null, primary key |
| `genre_id` | integer | not null |
| `generable_id` | integer | not null |
| `generable_type` | string | not_null |
| `created_at` | datetime | not null              |
| `updated_at` | datetime | not null |

`belongs_to :genreable, polymorphic: true`

## Collections table (Bonus)
| column   | datatype | details               |
|----------|---------|-----------------------|
| `id`     | integer | not null, primary key |
| `user_id`  | integer | not null              |
| `track_id` | integer | not null              |

* joins ```users``` with purchased ```tracks```