```js
{
   entities: {
      users: {
         37: {
            id: 37,
            username: 'ChelseaS87',
            email: 'chelsea@gmail.com',
            full_name: 'Chelsea Smith',
            password_digest: 'kdjhfk8984jsdv',
            session_token: 'jf4909ksdfjh879942sdj',
            created_at: 01/01/2020 12:32:46,
            updated_at: 05/17/2021 03:46:01
         }
      },
      boards: {
         2: {
            id: 2,
            title: 'To Do',
            creator_id: 37,
            collaborator_ids: null, 
            created_at: 02/27/2020 06:41:28,
            updated_at: 05/15/2021 11:20:59
         }
      },
      lists: {
         1: {
            id: 1,
            title: 'do today',
            board_id: 2,
            created_at: 05/09/2021 08:15:18,
            updated_at: 03/29/2021 19:20:59
         },
         2: {
            id: 2,
            title: 'do this week',
            board_id: 2,
            created_at: 05/09/2021 08:15:18,
            updated_at: 03/29/2021 19:20:59
         },
         3: {
            id: 3,
            title: 'do this month',
            board_id: 2,
            created_at: 05/09/2021 08:15:18,
            updated_at: 03/29/2021 19:20:59
         }
      },
      cards: {
         1: {
            id: 1,
            title: 'go to the gym 💪🏼',
            list_id: 1,
            description: "",
            due_date: null,
            created_at: 03/27/2021 06:41:28,
            updated_at: 03/29/2021 11:20:59
         },
         2: {
            id: 2,
            title: 'pick up medicine 💊',
            list_id: 1,
            description: "",
            due_date: null,
            created_at: 08/13/2021 18:21:48,
            updated_at: 08/13/2021 21:10:20
         },
         3: {
            id: 3,
            title: 'wash hair 💇🏻‍♀️',
            list_id: 1,
            description: "",
            created_at: 12/19/2021 09:15:18,
            updated_at: 015/29/2021 01:00:32
         },
         4: {
            id: 4,
            title: 'call dad 🥸',
            list_id: 2,
            description: "",
            created_at: 12/19/2021 09:15:18,
            updated_at: 015/29/2021 01:00:32
         },
         5: {
            id: 5,
            title: 'buy concert tickets 🎟',
            list_id: 2,
            description: "",
            created_at: 12/19/2021 09:15:18,
            updated_at: 015/29/2021 01:00:32
         },
         6: {
            id: 6,
            title: 'reorganize closet 🧦',
            list_id: 2,
            description: "",
            created_at: 12/19/2021 09:15:18,
            updated_at: 015/29/2021 01:00:32
         },
         7: {
            id: 7,
            title: 'zoom work happy hour 🥂',
            list_id: 2,
            description: "",
            created_at: 12/19/2021 09:15:18,
            updated_at: 015/29/2021 01:00:32
         },
         8: {
            id: 8,
            title: 'reorganize closet 🧦',
            list_id: 2,
            description: "",
            created_at: 12/19/2021 09:15:18,
            updated_at: 015/29/2021 01:00:32
         },
         9: {
            id: 9,
            title: 'visit this month's exhibit 🖼',
            list_id: 3,
            description: "",
            created_at: 12/19/2021 09:15:18,
            updated_at: 015/29/2021 01:00:32
         }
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