_Welcome to the traineeship wiki!_
# React Module

1. **Absolute paths**

> If we're talking about imports, they separated by 3 categories:
> ```
> libraries
>
> absolute paths
>
> relative paths
> ```
> Example:
> ```
> import React, { useState } from "react";
> import Box from "@mui/material/Box";
> import { Grid } from "@mui/material";
>
> import { NOTES } from "config/constants";
> import SelectedNote from "components/SelectedNote/SelectedNote";
>
> import NotesList from "./NotesList/NotesList";
> ```
> 1. Setup absolute paths for config/components and another 1st layer folders inside `src`
> 2. Sort imports by category

***

2. **Components VS Containers**

> You’ll find your components much easier to reuse and reason about if you divide them into two categories. Let's call them Container and Presentational components but you can also hear Fat and Skinny, Smart and Dumb, Stateful and Pure, Screens and Components, etc. These all are not exactly the same, but the core idea is similar. 
> 
> Presentational components are concerned with how things look, don’t specify how the data is loaded or mutated, receive data and callbacks exclusively via props.
> Container components are concerned with how things work, provide the data and behavior to presentational or other container components.
> 
> In case our component doesn't have any logic, there is no need to declare an additional container without logic/any kind of action.
> 
> Container should be define as it: _NotesListContainer_. Wrong: _NotesList_, _NotesListC_, _NotesListCont_.
> Component named like: _NotesList_
***

3. **File structure**
> Each file should contain no more than 100 strings. Only in pretty specific cases, more than. In case it's much more, you should separate file for the smallest parties. 
>
> Only one component/container is accepted per file. There are only some cases where one more additional SMALL component can exist in the file.
>
> Don't forget about nesting. Create additional folders inside the component(folder) that you want to divide.
***

4. **Null checks**
> Try to avoid using checks for null:
> 
> Right: `{isAuthorized && <TestTag><ChildrenTestTag /></TestTag>}`
> 
> Wrong: `{isAuthorized ? <TestTag><ChildrenTestTag /></TestTag> : null}`
***

5. **API** 
> Define all the API calls inside `src/api` folder. Create new folder inside for each theme of your application.
> In case you're using ReactQuery call useQuery only inside API folder. Not Container!
> 
> Example: 
> 
> Container: `const [isLoading, data] = useGetNotes();`
> 
> Hook inside API folder: 
> ```
> export const useGetNotes = () =>
>   useQuery(['notes'], async () => {
>       const { data } = await axiosInstance.get(`/notes`);
>
>       return data;
>   })
> ```
***

6. **Validations**
> All the validations should be provided both on client side and on server side.
> 
> Validations are stored inside separate files and imported to the Container as schema.
***

7. **Routers**
> Move all the routes to a separate constant variable. And reuse it in any place where required.
> 
> There is no need to duplicate them each time, because it will trigger a high risk of the typo.
***

8. **Utils**
> All the utils united by one theme should be defined inside one file!
***

9. **Constants and Magic numbers**
> When we declare a variable that contains a collection of items or plain value (string, number), without any getters/setters/calculations -> _uppercase_. Constant with getters/setters/calculations -> _camelcase_
> 
> Right:  `const NOTES_LIST = [{id: 0, title: "Qwerty", isActive: true}]; const activeNote = NOTES_LIST.find(note => note.isActive)`
> 
> Wrong: `const downloadTimeout = 1000; const notes = [{id: 0, title: "Qwerty", isActive: true}];`
> 
> Don't forget to declare a separate constant for each magic number. _Magic number_ - number, that you've used in any kind of calculations/etc, but no one knows what is it, and you will forget the goal of it in a few weeks.
***

10. **Props**
> Each prop should be defined using `PropTypes` library. 
> 
> There is no need to create separate constants for getting each prop. You can destruct it directly inside params: `const TestComponent = ({test, brest}) => ...`
***

11. **Styling**
> Try to style all the components using MUI [styled components](https://mui.com/pt/system/styled/). 
> 
> Please import already prepared classes/components or wrap components with specific MUI functions to get classes. But not use `useStyles` function inside the component.
***

12. **Lazy Loading**
> Lazy loading should be declared in a separate file `index.jsx`, but not inside imports of the containers/components.
***

13. **Testing**
> You should write tests at first for the utils, and also for the components.
> It will work by assigning id to some of the tags and checking their value/behavior.
***

14. **Integration**
> Will be added
***