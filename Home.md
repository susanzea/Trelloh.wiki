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

### boards
| column | type | details
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
| created_at |  |  |
| updated_at |  |  |

### lists
| column | type | details
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
|  |  |  |
|  |  |  |
|  |  |  |
| created_at |  |  |
| updated_at |  |  |

### cards
| column | type | details
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
|  |  |  |
|  |  |  |
|  |  |  |
| created_at |  |  |
| updated_at |  |  |

### comments
| column | type | details
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
| created_at |  |  |
| updated_at |  |  |


