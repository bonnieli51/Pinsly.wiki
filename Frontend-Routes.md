## Frontend Routes 

### Not Logged In 
+ `/`  
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm` 

### Logged In 
+ `/home`
  + `PinIndex`
    + `PinIndexItem`
+ `/users/:userId`
  + `Profile`
  + `BoardIndex`
    + `BoardIndexItem` 
+ `/pins/new`
  + `NewPinForm`
+ `/pins/:pinId/edit`
  + `EditPinForm`
+ `/pins/:pinId/`
  + `ShowPin`