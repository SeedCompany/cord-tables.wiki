**Objective**: to refactor cord-api's repo functions to call cord-field's api and return the information in the same shape as what cord-field is expecting from cord-api. 

***
# Cord API
The repo calls of the following functions in the service files need to be refactored:
- `readOne`
- `readMany`
- `create`
- `list`
- `delete`
- `update`

## readOne
`getFromCordTables` with id as a parameter (see Calling cordtables section for more info)
```
```








## Calling cordtables 
Use the `getFromCordTables` function call from the `cord-api-v3/src/common/cordtables.ts` file. 

The function takes two parameters:
- `cordTablesPath`, which is the path from the base url (by default, `http://localhost:8080`) to your endpoint. For language `readOne`, the path would be `sc/languages/read`. 
- `additonalParams` these are the parameters you want to pass to the cordtables' http call. for example, you would pass the `id` parameter of the `sc/languages/read` to the function call using
```
await getFromCordTables('sc/languages/read', {
   id: langId
});
```




