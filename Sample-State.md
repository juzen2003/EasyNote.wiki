# Sample State
```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "demobot",
        // notebooksId: [1]
      }
    },
    notes: {
      1: {
        id: 1
        title: "Coding Note - W7D4",
        body: "Redux is so fun",
        // tagsId: [1],
        notebookId: 1,
        userId: 1
      }
    },
    notebooks: {
      1: {
        id: 1,
        title: "Coding Journal",
        // notesId: [1],
        userId: 1
      }
    },
    tags: {
      1: {
        id: 1,
        name: "CodeIsLife",
      }
    },
    taggings: {
      1: {
        id: 1,
        noteId: 1,
        tagId: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    noteForm: ["Note body cannot be blank"],
  },
  session: {
    id: 57,
    username: "iAmNotBot",
  }
}
```
