## Database Design

## Foreign Key Naming
`[column_name]_[foreign schema]_[foreign table]_[foreign column]`  

```
create table sc.field_zones(
  ...
  director_admin_people_id varchar(32) not null references admin.people(id),
  ...
);  
```

## Foreign Key Constraint Naming
`fk_[referencing table name]_[referencing field name]__[referenced schema name]_[referenced table name]_[referenced field name]`  