## Frontend Routes
Components
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer` (only for splash page)

The following routes, contained within in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/notes`
  + `NotesIndex`
    + `NotesIndexItem`
    + `NotesShow`
+ `/notes/new`
  + `NoteForm`
+ `/notes/edit`
  + `NoteForm`
+ `/notebooks/:notebookId`
  + `NotebooksIndex`
    + `NotebooksIndexItem`
    + `NotebooksShow`
+ `/tags`
  + `TagsIndex`
  + `TagsShow`
