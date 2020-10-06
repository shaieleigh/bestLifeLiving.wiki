# [BLL SCHEMA](https://drawsql.app/appacademy/diagrams/bll/embed)

![BLL SCHEMA](https://raw.githubusercontent.com/shaieleigh/bestLifeLiving/master/wikiImages/bllSchema4.png)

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
| date        | timestamp     | non-nullable |
| time        | timestamp     | non-nullable |

userId- references User Table's ID 

category- allow null: false

date- allow null: false

time- allow null: false

Appointments Table has a Many to One relationship with the Users Table

## To Do List

| Column Name | Data Type     | Specifics |
| ---         | ---           | ---       |
| id          | integer       | primary key, unique, non-nullable |
| userId      | integer       | non-nullable |
| category    | varchar       | non-nullable  |
| item        | varchar       | non-nullable |
| due date    | timestamp     | nullable |
| is_complete | boolean       | non-nullable |

userId- references User Table's ID

category- allow null: false

item- allow null: false

due_date- allow null: true

is_complete- allow null: false

To Do List Table has a Many to One relationship with Users Table

## Friends Mediate

| Column Name | Data Type     | Specifics |
| ---         | ---           | ---       |
| id          | integer       | primary key, unique, non-nullable |
| userOneId   | varchar       | non-nullable |
| userTwoId   | varchar       | non-nullable |

userOneId- allowNull: false

userTwoId- allowNull: false

Friends Mediate Table is an intermediary table for the Many to Many relationship between Users Table and Users Table

## Daily Motivational Quote

| Column Name | Data Type     | Specifics |
| ---         | ---           | ---       |
| id          | integer       | primary key, unique, non-nullable |
| quote       | varchar       | unique, non-nullable |

quote- unique: true, allow-null: false




 


