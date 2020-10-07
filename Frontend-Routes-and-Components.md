## Component Hierarchy

The components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component in here)
    + `Footer`

## Frontend Routes
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/browse`
  + `MovieIndex`
    + `MovieIndexItem`
+ `users/:userId/list`
  + `ListIndex`
    + `ListIndexItem`
+ `/browse/genres`
  + `GenreIndex`
    + `GenreIndexItem`


If time permits: 
+ `/users/:userId`
  + `ProfileComponent`