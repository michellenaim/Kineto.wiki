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
  + `Home Page`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/browse`
  + `MovieIndex`
    + `MovieIndexItem`
+ `/browse/genre/:genreid`
  + `GenreIndex`
    + `GenreIndexItem`
+ `/mylist`
  + `ListIndex`
    + `ListIndexItem`



If time permits: 
+ `/users/:userId`
  + `ProfileComponent`