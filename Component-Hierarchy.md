# EasyNote Component Hierarchy
## Root
+ `App`
  + `NavBar`
  + `MainPage`
    + `SessionForm`
  + `Footer`

## SessionForm
+ `SessionFormContainer`
  + `SessionForm` (login form)

[[/images/SessionForm_HomePage.xml|Home Page]]

## General (after login)
+ `App`
  + `NavSideBar`
  + `PopOutSideBar`
    + `NotesContainer`
    + `NotebooksContainer`
    + `TagsContainer`
  + `RichTextEditorContainer`

## Notes
  + `NotesContainer`
    + list of `Notes`

## Notebooks
  + `NotebooksContainer`
    + list of `Notebooks`

## Tags
  + `tagsContainer`
    + list of `tags`

## Rich-text editing
  + `RichTextEditorContainer`
    + `textArea`
