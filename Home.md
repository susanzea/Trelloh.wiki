## :small_blue_diamond:MVP List:small_blue_diamond:
In Trelloh, users will be able to:
* Create boards
* Create lists & sards
* Share Boards
* Post comments and due dates
* Bonus: Send invite links for their board


## :small_blue_diamond:Database Schema:small_blue_diamond:
### users
| column | type | details
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| full name | string | not null |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- has_many boards
- has_many cards
- has_many comments

### boards
| column | type | details
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| title | string | not null |
| creator_id | integer | not null, indexed, foreign key |
| collaborator_ids(?) | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- belongs_to user
- has_many lists
- has_many cards through lists
- has_many comments through cards

### lists
| column | type | details
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| board_id |integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- belongs_to board
- has_many cards
- has_many comments through cards

### cards
| column | type | details
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| list_id | integer | not null, foreign key |
| title | string | not null |
| description | string | optional|
| due_date | datetime | optional |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- belongs_to user
- belongs_to list
- has_many comments

### comments
| column | type | details
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| card_id | integer | not null, foreign key |
| body | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- belongs_to user
- belongs_to card


## :small_blue_diamond:Sample State:small_blue_diamond:
```js
{
   entities: {
      comments: {
         1: {
            id: 1
            card_id: 2
            body: "What do you all think of this layout?"
         },
         2: {
            id: 2
            card_id: 3
            body: "I think I'll need an extension on this."
         },
         3: {
            id: 3
            card_id: 3
            body: "This is a great idea!"
         },
      }
   }
}
```
