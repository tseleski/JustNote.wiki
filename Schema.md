# Database Schema

### users
| Column          | Data Type     | Details                 |
| --------------- | ------------- | ----------------------- |
| id              | integer       | not null, primary key   |
| email           | string        | not null, index, unique |
| password_digest | string        | not null                |
| session_token   | string        | not null, unique        |
| created_at      | datetime      | not null                |
| updated_at      | datetime      | not null                |

### notebooks

| Column          | Data Type     | Details                    |
| --------------- | ------------- | -----------------------    |
| id              | integer       | not null, primary key      |
| title           | string        | not null, unique on user_id|
| user_id         | integer       | not null, index            |
| created_at      | datetime      | not null                   |
| updated_at      | datetime      | not null                   |

### notes
| Column          | Data Type     | Details                    |
| --------------- | ------------- | -----------------------    |
| id              | integer       | not null, primary key      |
| title           | string        | not null, unique on user_id|
| content         | string        | not null                   |
| user_id         | integer       | not null, index            |
| notebook_id     | integer       | not null, index            |
| created_at      | datetime      | not null                   |
| updated_at      | datetime      | not null                   |

### tags
| Column          | Data Type     | Details                    |
| --------------- | ------------- | -----------------------    |
| id              | integer       | not null, primary key      |
| name            | string        | not null, unique           |
| created_at      | datetime      | not null                   |
| updated_at      | datetime      | not null                   |

### taggings
| Column          | Data Type     | Details                             |
| --------------- | ------------- | ----------------------------------- |
| id              | integer       | not null, primary key               |
| tag_id          | integer       | not null, index, unique on note_id  |
| note_id         | integer       | not null, index, unique on tag_id   |
| created_at      | datetime      | not null                            |
| updated_at      | datetime      | not null                            |
