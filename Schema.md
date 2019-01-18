# Database Schema

### users
| Column          | Data Type     | Details                              |
| --------------- | ------------- | -----------------------              |
| id              | integer       | not null, primary key                |
| email           | string        | not null, index, foreign key, unique |
| password_digest | string        | not null                             |
| session_token   | string        | not null, unique                     |
| created_at      | datetime      | not null                             |
| updated_at      | datetime      | not null                             |

### notebooks

| Column          | Data Type     | Details                                 |
| --------------- | ------------- | -----------------------                 |
| id              | integer       | not null, primary key                   |
| title           | string        | not null, unique on user_id             |
| user_id         | integer       | not null, index, foreign key            |
| created_at      | datetime      | not null                                |
| updated_at      | datetime      | not null                                |

### notes
| Column          | Data Type     | Details                                 |
| --------------- | ------------- | -----------------------                 |
| id              | integer       | not null, primary key                   |
| title           | string        | not null, unique on user_id             |
| content         | text          | not null                                |
| user_id         | integer       | not null, index, foreign key            |
| notebook_id     | integer       | not null, index, foreign key            |
| created_at      | datetime      | not null                                |
| updated_at      | datetime      | not null                                |

### tags
| Column          | Data Type     | Details                    |
| --------------- | ------------- | -----------------------    |
| id              | integer       | not null, primary key      |
| name            | string        | not null, unique           |
| created_at      | datetime      | not null                   |
| updated_at      | datetime      | not null                   |

### taggings
| Column          | Data Type     | Details                                          |
| --------------- | ------------- | -----------------------------------              |
| id              | integer       | not null, primary key                            |
| tag_id          | integer       | not null, index, unique on note_id, foreign key  |
| note_id         | integer       | not null, index, unique on tag_id, foreign key   |
| created_at      | datetime      | not null                                         |
| updated_at      | datetime      | not null                                         |
