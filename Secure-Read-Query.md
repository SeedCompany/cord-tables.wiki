The following is a snippet that reflects our current pattern for secure list on a table

```sql
            with row_level_access as 
            (
                select row 
                from admin.group_row_access as a  
                inner join admin.group_memberships as b 
                on a.group_id = b.group_id 
                inner join admin.tokens as c 
                on b.person = c.person
                where a.table_name = 'sc.languages_ex'
                and c.token = :token
            ), 
            column_level_access as 
            (
                select column_name 
                from admin.global_role_column_grants a 
                inner join admin.global_role_memberships b 
                on a.global_role = b.global_role 
                inner join admin.tokens c 
                on b.person = c.person 
                where a.table_name = 'sc.languages_ex'
                and c.token = :token
            )
            select 
        
            case
                when 'id' in (select column_name from column_level_access) then id 
                when (select exists( select id from admin.global_role_memberships where person = (select person from admin.tokens where token = :token) and global_role = 1))  then id 
                when owning_person = (select person from admin.tokens where token = :token) then id 
                else null 
            end as id,
            case
                when 'language_name' in (select column_name from column_level_access) then language_name 
                when (select exists( select id from admin.global_role_memberships where person = (select person from admin.tokens where token = :token) and global_role = 1))  then language_name
                when owning_person = (select person from admin.tokens where token = :token) then language_name
                else null 
            end as language_name
from sc.languages_ex 
            where id in (select row from row_level_access) or 
                (select exists( select id from admin.global_role_memberships where person = (select person from admin.tokens where token = :token) and global_role = 1)) or
                owning_person = (select person from admin.tokens where token = :token);

```

- `:token` is a named parameter that is passed in using `JdbcTemplate`.
- The table and column names are hand written. Each table has its own custom query in that sense. Abstractions are currently forbidden. 