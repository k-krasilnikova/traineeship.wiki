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

> You’ll find your components much easier to reuse and reason about if you divide them into two categories. I call them Container and Presentational components* but I also heard Fat and Skinny, Smart and Dumb, Stateful and Pure, Screens and Components, etc. These all are not exactly the same, but the core idea is similar. 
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

***

4. **Null checks**

***

5. **API** 

***

6. **Validations**

***

7. **Routers**

***

8. **Utils**

***

9. **Constants and Magic numbers**

***

10. **Props**

***

11. **Styling**

***

12. **Lazy Loading**

***

13. **Testing**

***

14. **Integration**

***