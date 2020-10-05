# [BLL SCHEMA](https://drawsql.app/appacademy/diagrams/bll/embed)

![BLL SCHEMA](https://raw.githubusercontent.com/shaieleigh/bestLifeLiving/master/wikiImages/bLLSchema.png)

## Users Table

| Column Name | Data Type | Specifics |
| ---         | ---       | ---       |
| id          | integer   | primary key, unique, non-nullable |
| email       | varchar   | unique, non-nullable |
| hashedPassword | varchar | unique, non-nullable |
| username    | varchar   | non-nullable |

email- unique: true, allow null: false

hashedPassword- unique: true, allow null: false

username- allow null: false

Users Table has a One to Many relationship with Appointments

Users Table has a One to Many relationship with To Do Lists

Users Table has a One to Many relationship with Users Following

Users Table has a One to Many relationship with Users Followed

Users Table has a One to One relationship with Users Following

Users Table has a One to One relationship with Users Followed

## Blogs

| Column Name | Data Type     | Specifics |
| ---         | ---           | ---       |
| id          | integer       | primary key, unique, non-nullable |
| title       | varchar       | nullable  |
| blog        | text(for now) | non-nullable |
| description | varchar       | nullable  |
| mediaUrl    | varchar       | nullable  |
| userId      | integer       | non-nullable |
| blogType    | enum          | non-nullable |

title- allow null:true

blog- allow null:false

description- allow:true

mediaUrl- allow null:true

userId- references User Table's ID 

blogType- allow null:false, enum: 'audio', 'video', 'image', 'quote', 'text', 'giphy'

Blog Table has a Many to One relationship with UsersTable