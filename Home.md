## :small_blue_diamond:MVP List:small_blue_diamond:
Trelloh is a clone of Trello that allows users to create and share organizational boards. A boards will consist of 1+ lists. Each list will contain 0+ cards. Each card can have comments and/or a due date.

### 1. Hosting on Heroku (0.5 days)

### 2. Splash/User Authentication (2 days)
- user will be brought to splash page with art and overview of Trelloh
- once user clicks signup, they can register
- error messages will appear if user signs up with invalid creds
- once user clicks on Login, they'll have the option to login in as themselves or the demo
- error messages will appear if user logs in with invalid creds

### 3. Boards (3 days)
- logged in users will be brought to a page with icons of their boards
- they will also see a button to create a new board. If they click it, a modal will pop up requesting a name.
- mini bonus feature: users can set a background image for their board
-bonus feature: users can make a copy of a board template.

### 4. Lists & Cards (3 days)
- users can add a list to a board
- users can edit the name of a list
- users can add cards to a list
- users can drag cards between lists
- users can delete a card
- users can delete a list (archive if time allows)

### 5. Post Comments & Due Dates (2 days)
- users can add text comments to boards and/or set a due date
- due date can be set using a clickable pop up calendar

### 6. Share Boards (1 day)
- multiple people can contribute to a board

### 7. Production README (0.5 days)

## BONUS FEATURE (if time allows)
- Send invite links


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
-has many collaborators through collaborator_id source users
- has_many lists
- has_many cards through lists
- has_many comments through cards

### lists
| column | type | details
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| title | string | not null |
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
| creator_id | integer | not null, foreign key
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
      users: {
         37: {
            id: 37,
            username: 'pestopriestess',
            email: 'chelsea@chelsea.com',
            full_name: 'Chelsea Smith',
            password_digest: 'kdjhfkjsdv',
            session_token: 'ksjfksdfjhsdj',
            created_at: 01/01/2020 12:32:46,
            updated_at: 05/17/2021 03:46:01
         },
         1110: {
            id: 1110,
            username: 'nutellapastor',
            email: 'AndresG@brown.edu',
            full_name: 'Andres Guggenheim',
            password_digest: 'fkdjvnfiun',
            session_token: 'dkjnfkjvnkdjkjo',
            created_at: 08/23/1999 10:58:00,
            updated_at: 09/17/2020 09:27:56
         }
      },
      boards: {
         1: {
            id: 1,
            title: "grocery shopping",
            creator_id: 37,
            collaborator_ids: 2,
            created_at: 02/17/2018 11:11:11,
            updated_at: 09/22/2021 10:18:50
         },
         2: {
            id: 2,
            title: 'errands',
            creator_id: 1110,
            collaborator_ids: null, 
            created_at: 03/27/2021 06:41:28,
            updated_at: 03/29/2021 11:20:59
         },
      },
      lists: {
         1: {
            id: 1,
            title: 'produce',
            board_id: 1,
            created_at: 05/09/2021 08:15:18,
            updated_at: 03/29/2021 19:20:59
         },
         2: {
            id: 2,
            title: 'aspirin',
            board_id: 2,
            created_at: 12/19/2021 09:15:18,
            updated_at: 015/29/2021 01:00:32
         },
      },
      cards: {
         1: {
            id: 1,
            title: 'bananas',
            list_id: 1,
            due_date: null,
            created_at: 03/27/2021 06:41:28,
            updated_at: 03/29/2021 11:20:59
         },
         2: {
            id: 1,
            title: 'pick up medicine',
            list_id: 2,
            due_date: null,
            created_at: 08/13/2021 18:21:48,
            updated_at: 08/13/2021 21:10:20
         },
      },
      comments: {
         1: {
            id: 1,
            card_id: 2,
            body: 'get organic'
         },
         2: {
            id: 2,
            card_id: 3,
            body: "no, they're too expensive."
         },
         3: {
            id: 3,
            card_id: 3,
            body: 'get Tylenol too'
         }
      }
   }
}
```

## :small_blue_diamond:Frontend Routes & Components:small_blue_diamond:
### frontend routes
- `/`
   - `splash page`
- `/login`
   - `SessionForm`
- `/signup`
   -'CreateUserForm'
- `/boards`
   - `UsersBoardsIndex`
- `/board/new`
   - `BoardForm`
- `/boards/:board_id`
   - `BoardShow`
- '/boards/cards/:card_id'
   - `CardShow`
- `/boards/cards/new`
   - `CardForm` 
- '/boards/cards/comments'
   - `CommentsIndex(that belong to card)`
- `/boards/cards/comments/new`
   - `CommentForm` 
