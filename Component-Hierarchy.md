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

## General (after login)
+ `App`
  + `NavSideBar`
  + `PopOutSideBar`
    + `NotesIndexContainer`
    + `NotebooksIndexContainer`
    + `TagsContainer`
  + `RichTextEditorContainer`

## Notes
  + `NotesIndexContainer`
    + `NotesIndex`
    + `NotesIndexItem` (single note)

## Notebooks
  + `NotebooksIndexContainer`
    + `NotebooksIndex`
    + `NotebooksIndexItem` (single notebook)

## Tags
  + `tagsContainer`
    + `tagsList`

## Rich-text editing
  + `RichTextEditorContainer`
    + `textArea`
