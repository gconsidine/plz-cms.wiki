**admin** is one of several components of **plz-cms** that can be toggled on or off and configured in your **plz-cms** configuration.  **admin** contains functionality for all administrative tasks including: user CRUD actions, mailing, roles (restricting/allowing access to users based on roles and a given route), validating required fields on insert, and more.
 
The complete table of contents for **admin**'s API is listed below.  Alternatively you can browse the complete **plz-cms** API by verb category [here](https://github.com/gconsidine/plz-cms/wiki/admin/).

### API documentation

--

#### plz.create.user(options, callback)

Creates and stores a user in the database specified in the configuration.  [Required Fields](add later) can be added in the [plz-cms configuration](add later) for user creation.  Additional fields can also be passed without any configuration so long as the default required fields listed below are present. 

**options** `<object>`

```
{
  email: <string>
}
```

**callback** `<function>`

```
function (error, result) { //implementation }
```

`error <boolean>`: Indicates success or failure of the operation

`result <object>`: A standardized client-side-ready object [result](add later)

--

##### plz.get.user
##### plz.edit.user
##### plz.remove.user
##### plz.login.user
##### plz.allow.user
##### plz.restrict.user
##### plz.prep.reset
##### plz.send.reset
##### plz.authorize.reset
##### plz.complete.reset
##### plz.send.activation
##### plz.authorize.activation
##### plz.complete.activation



