```
smap_coding_challenge=> \d consumption_consumption
                                       Table "public.consumption_consumption"
   Column    |           Type           | Collation | Nullable |                       Default
-------------+--------------------------+-----------+----------+-----------------------------------------------------
 id          | integer                  |           | not null | nextval('consumption_consumption_id_seq'::regclass)
 datetime    | timestamp with time zone |           | not null |
 consumption | numeric(6,2)             |           | not null |
 user_id     | integer                  |           | not null |
```