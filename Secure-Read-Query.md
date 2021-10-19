The following is a snippet that reflects our current pattern for secure list on a table

```sql
with row_level_access as -- this CTE is used to determine if the requestor has access to the row via an explicit row grant
(
    select row 
    from admin.group_row_access as a  
    inner join admin.group_memberships as b 
    on a.group_id = b.group_id 
    inner join admin.tokens as c 
    on b.person = c.person
    where a.table_name = 'sc.languages_ex' -- hard coded table name
    and c.token = :token
), 
column_level_access as -- this CTE is used to determine if the requestor has access to the column via a column grant on any of their assigned roles
(
    select column_name 
    from admin.global_role_column_grants a 
    inner join admin.global_role_memberships b 
    on a.global_role = b.global_role 
    inner join admin.tokens c 
    on b.person = c.person 
    where a.table_name = 'sc.languages_ex' -- hard coded table name
    and c.token = :token
)
select 
        
case
    when 'id' in (select column_name from column_level_access) then id -- explicit access via a grant
    when (select exists( select id from admin.global_role_memberships where person = (select person from admin.tokens where token = :token) and global_role = 1))  then id -- if a requestor has the Administrator role they automatically get access to every column, each column needs this line
    when owning_person = (select person from admin.tokens where token = :token) then id -- if a requestor is the owning_person they get access to every column. each column needs this line.
    else null -- access is not grant implicitly for any column
end as id

-- duplicate the above CASE for each column in the table

from sc.languages_ex 
    where 
        id in (select row from row_level_access) or 
        (select exists( select id from admin.global_role_memberships where person = (select person from admin.tokens where token = :token) and global_role = 1)) or
        owning_person = (select person from admin.tokens where token = :token);

```

- `:token` is a named parameter that is passed in using `JdbcTemplate`.
- The table and column names are hand written. Each table has its own custom query in that sense. Abstractions are currently forbidden. 