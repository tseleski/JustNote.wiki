# Sample State

```js
{
  entities: {
      notes: {
         1: {
           id: 1,
           title: "To do today",
           content: "wash the car",
           notebookId: 3,
           created_at: Thurs Dec 18 2018 08:12:59 GMT (EST),
           updated_at: Fri Dec 19 2018 08:12:59 GMT (EST),
           tagIds: [2, 8]
         },
         2: {
           id: 2,
           title: "To do tomorrow",
           content: "call grandma",
           notebookId: 3,
           created_at: Thurs Dec 18 2018 08:12:59 GMT (EST),
           updated_at: Sun Dec 19 2018 08:12:59 GMT (EST),
           tagIds: []
         },
         3: {
           id: 3,
           title: "Things I like",
           content: "peanut butter and jelly",
           notebookId: 1,
           created_at: Tues Dec 16 2018 08:12:59 GMT (EST),
           updated_at: Tues Dec 16 2018 08:12:59 GMT (EST),
           tagIds: [3, 1, 8]
         }, 
       },
       notebooks: {
           1: {
             id: 1,
             title: "To do",
             noteIds: [1, 2],
           },
           2: {
             id: 2,
             title: "Favorites",
             noteIds: [3],
           },
        },
       tags: {
          1: {
             name: 'fun',
             noteIds: [1, 2],
          }
       }
     }
     ui: {
       loading: true
     },
     errors: {
       login: ["Incorrect email/password"],
     },
     session: { currentUserId: 13 }
}
```

