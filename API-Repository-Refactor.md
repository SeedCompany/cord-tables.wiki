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

## Steps for adding a component...

- Add a `static readonly TablesToDto` constant variable to the [component]/dto/[component].dto.ts file, with the keys being the keys you would read out from cordtables and the values being the keys they are supposed to be in the cord api. Refer to the component's dto prop keys for this.
```
// For example...
static readonly TablesToDto = {
   id: 'id',
   created_at: 'createdAt'    // props from cordtables is usually just snaked_cased version of what's in cord field api.
   ...
}
```
- Add your data shapes for what is coming from and to cordtables. Create a new file with path/convention: `[component]/dto/tables-[component].ts`. You'll need a base shape, a Read shape, and a list shape. For languages, it's `TablesLanguage`, `TablesReadLanguage`, and `TablesLanguages`, respectively. Take a look at the `language/dto/tables-language.dto.ts` file for an example.

- edit the repo file [component].repository.ts file, and edit the function to call `getFromTables` and transform functions for what you need to do.
```
// For example...
async readOne(langId: ID): Promise<UnsecuredDto<Language>> {
const response = await getFromCordTables('sc/languages/read', {
      id: langId,
    });
    const language = response.body;
    const iLanguage: TablesReadLanguage = JSON.parse(language);

    const dto: UnsecuredDto<Language> = transformToDto(
      iLanguage.language,
      Language.TablesToDto,

      // We don't have 'pinned' returning from tables yet, so just hacking it in....
      { pinned: false }  
    );
    return dto;
}

```

## Calling getFromcordtables 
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
You have helper functions that will do the following transformations:
- Tables shape -> API shape
- API dto shape -> Tables shape

They are located in the common/cordtables.ts file
`transformToDto` - you'll use this when you have a payload from cordtables and have to "cord-api"-ify it. it has three parameters:
- `payloadOrResponse`: the response you've gotten from the `getFromCordTables` call
- `tablesToDtoMap`: This is going to be the static readonly variable you've defined in the component's dto file. for example, for languages you'd provide `Language.TablesToDto` as the parameter.
- `addionalKeyValPairs`: this is for anything else that wouldn't be directly covered, in other words, exceptional cases. So far I've used this for defining `{pinned: false}` for language because we don't have `pinned` as a response from cordtables yet, and I've also used it for `ethnologue: ethnologueId` for putting together a payload. See `language.repository.ts` file for the examples.

***
# Cordtables
Some notes on what I had to do with cordtables...
- finish building out the create input for language
- add sort, order, and filter to list.
- tweak the jdbcResult to where it'll return all of components for list

