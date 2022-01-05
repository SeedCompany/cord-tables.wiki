**Objective**: to refactor cord-api's repo functions to call cord-field's api and return the information in the same shape as what cord-field is expecting from cord-api. 
See Cord-api-v3 repo's `main-repo` for an example with languages.

For adding features, branch off of the `main-repo` branch, add your features, then PR and merge back to `main-repo`. `main-repo` is going to be considered our 'main' branch of development, and will be rebased on the `develop` branch periodically.

***
# Cord API

The repo calls of the following functions in the service files need to be refactored:
- `readOne`
- `readMany`
- `create`
- `list`
- `delete`
- `update`

### readOne
Let's walk through `readOne`...

- `getFromCordTables` with id as a parameter (see Calling cordtables section for more info)
```
const response = await getFromCordTables('sc/languages/read', {
      id: langId,
    });
```

- get the response body, parse it to a cordtables shape, then transform the cordtables shape to cord api's cooresponding dto (see transform functions, dto shapes, and/or table shapes for more info)
```
 const language = response.body;
 const iLanguage: TablesReadLanguage = JSON.parse(language);

    const dto: UnsecuredDto<Language> = transformLanguagePayloadToDto(
      iLanguage.language
    );
```

- secure the response, which is not fully implemented yet, but for now doing this:
`await this.secure(dto, session);`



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
Make sure that you get a `token` and redefine the `token` variable with your own. I don't have it implemented to get it from an env variable or settings file yet.

## DTO and cordtables shapes
There are dto shapes already defined in the cord-api-v3 repo for each component. You'll have several flavors of your component: `UnsecuredDto<Your_Component>`, `Create[YOUR_COMPONENT]`, `[YOUR_COMPONENT]ListOutput`, etc. When you send/receive to and from cordtables, you're going to be dealing with either going from cordtables shape to cord-api-v3 shape, or cord-api-v3 shape to cordtables shape. Create a new file for the cordtables shapes in your component's `dto` folder. for language, I named mine `tables-language.dto.ts`


## Transformation Functions
You'll make functions that will do the following transformations:
- Tables shape -> API shape
- API dto shape -> Tables shape

### Tables shape -> API shape
You'll need this transformation for when you've gotten data from cordtables and need to return it to the user (like readOne)
These functions take a payload shape from cordtables and maps it into a corresponding cord-api UnsecuredDto<> shape. You're going to need to make your own for components that you do, but it's pretty much like this:
```
export function transform[YOUR_COMPONENT]PayloadToDto(obj: Tables[YOUR_COMPONENT]) {
    return {
        id: obj.id,
        someProp: obj.some_prop
    }
}
```
you're going to usually just convert snake_case to camelCase (which I have been thinking of making a cool generic function for, but some of the props are under a different name, so it'd make the function pretty complicated, but if you want to go for it, go for it).

### API dto shape -> Tables shape
This transformation is used for making a call to cordtables with information from cord API (like create/edit)
Looks like this: 
```
export function transform[YOUR_COMPONENT]DtoToPayload(obj: Create[YOUR_COMPONENT]) {
    return {
        some_prop: obj.someProp
    }
}
```
pretty much just camelCase to snake_case.
only the createLanguage transformation function is done for now, haven't figured out edit yet


***
# Cordtables
Some notes on what I had to do with cordtables...
- finish building out the create input for language
- add sort, order, and filter to list.
- tweak the jdbcResult to where it'll return all of components for list

