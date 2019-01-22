## Frontend Routes
Components
+ `Root`
  + `App`
    + `NavBar`
    + Main Component - composed of:
       + `Side NavBar`
       + `Notes Index`
       + `Notes Show`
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
  + `NotebooksShow` (`FilteredNotesShow`)
+ `/tags`
  + `TagsIndex`
  + `TagsShow` (`FilteredNotesShow`)
