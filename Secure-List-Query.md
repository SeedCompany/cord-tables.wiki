## Security Tables

```
admin.people

admin.roles
admin.role_column_grants
admin.role_table_permissions
admin.role_memberships
admin.role_all_data_column_grants

admin.groups
admin.group_row_access
admin.group_memberships
admin.organization_administrators

admin.tokens

```

## Access Concepts

1. Tokens are used in every secure request to the API.  They are a property of the request object and not held in a header.
2. Tokens are matched to a person in the people table. 
3. A person's permissions are then collected from the groups and roles tables.
4. The collection of permissions represents the allow-list of data cells that a person has access to.
5. The secure list/read query utility functions provide an abstraction that applies all our currently implemented business and security rules.

## Table Descriptions

`admin.roles` simply holds the list of role names and `id`s.  
`admin.role_column_grants` lists the columns in each table that a role grants access to. If a user has access to a column via this table, they still need access to the rows via a grant in the `admin.group_row_access` table.  
`admin.role_table_permissions` lists whether a role can create or delete on a specific table. 
`admin.role_memberships` lists the people that have a membership to each role.  
`admin.role_all_data_column_grants` lists the columns that each role can read or edit regardless of their group memberships. An entry into this table grants a person with the specified role total access to an organization's data in each column granted.  

`admin.groups` holds the list of group names and their `id`s. Groups are used to grant access to rows.  
`admin.group_row_access` grants a group access to a specific row in a specific table. If a user has access to a row via this table, they still need access to the columns via a grant in the `admin.column_grants` table.  
`admin.group_memberships` lists the people who have membership to each group.   
`admin.organization_administrators` lists administrators over organizations. They have access to all of an org's data but cannot access the data from another org. They don't have full database access.

## Security Concepts

1. If a user is a member of the `Administrators` role, they get access to all data in the database.  
2. If a user has an entry in the `admin.organization_administrators` table, then the group granted in that table represent the `owning_group` that they get complete access to. Any row that has the `owning_group` column matching their org they will have full access to.
3. A user's groups (row grants) and roles (column grants) are combined to determine exactly which cells they have access to.
4. A public role and group exists. Database queries are written to determine if a cell has been opened to the public. All users are granted access to these cells.  




