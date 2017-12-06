## submissions

| Column Name | PK    | FK    | Data Type     | Allow Nulls | Autoincrement |
| :---------- | :---- | :---- | :------------ | :---------- | :------------ |
| id          | true  |       | int           | false       | true          |
| url         | false | false | nvarchar(MAX) | true        | false         |
| referrer    | false | false | nvarchar(MAX) | true        | false         |
| created_at  | false | false | datetime      | true        | false         |
| bcc         | false | false | nvarchar(MAX) | true        | false         |
| cc          | false | false | nvarchar(MAX) | true        | false         |
| debug       | false | false | int           | true        | false         |
| form name   | false | false | nvarchar(MAX) | true        | false         |
| redirect    | false | false | nvarchar(MAX) | true        | false         |
| reply_to    | false | false | nvarchar(MAX) | true        | false         |
| subject     | false | false | nvarchar(MAX) | true        | false         |
| [to]        | false | false | nvarchar(MAX) | true        | false         |

## fields

| Column Name   | PK    | FK    | Data Type     | Allow Nulls | Autoincrement |
| :------------ | :---- | :---- | :------------ | :---------- | :------------ |
| id            | true  |       | int           | false       | true          |
| submission_id | false | true  | int           | false       | false         |
| name          | false | false | nvarchar(MAX) | true        | false         |
| value         | false | false | nvarchar(MAX) | true        | false         |
