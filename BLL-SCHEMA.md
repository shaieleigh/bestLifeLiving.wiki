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

Users Table has a Many to Many relationship with Users Following

Users Table has a Many to Many relationship with Users Followed

## Appointments

| Column Name | Data Type     | Specifics |
| ---         | ---           | ---       |
| id          | integer       | primary key, unique, non-nullable |
| userId      | integer       | non-nullable |
| category    | varchar       | non-nullable  |
| date        | date          | non-nullable |

userId- references User Table's ID 

category- allow null: false

date- allow null: false

Appointments Table has a Many to One relationship with the Users Table

## To Do List

| Column Name | Data Type     | Specifics |
| ---         | ---           | ---       |
| id          | integer       | primary key, unique, non-nullable |
| userId      | integer       | non-nullable |
| category    | varchar       | non-nullable  |
| item        | varchar       | non-nullable |

userId- references User Table's ID

category- allow null: false

item- allow null: false

To Do List Table has a Many to One relationship with Users Table

## Users Followed

| Column Name | Data Type     | Specifics |
| ---         | ---           | ---       |
| id          | integer       | primary key, unique, non-nullable |
| mainUserId  | integer       | non-nullable |
| followedUserId | integer    | non-nullable |

mainUserId- allow null: false

followedUserId- allow null: false

Users Followed Table has a Many to Many relationship to Users Table



 


