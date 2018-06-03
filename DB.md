```
smap_coding_challenge=> \d consumption_consumption
                                       Table "public.consumption_consumption"
   Column    |           Type           | Collation | Nullable |                       Default
-------------+--------------------------+-----------+----------+-----------------------------------------------------
 id          | integer                  |           | not null | nextval('consumption_consumption_id_seq'::regclass)
 datetime    | timestamp with time zone |           | not null |
 consumption | numeric(6,2)             |           |          |
 user_id     | integer                  |           | not null |
```

```
smap_coding_challenge=> \d consumption_user;
                Table "public.consumption_user"
 Column |         Type         | Collation | Nullable | Default
--------+----------------------+-----------+----------+---------
 id     | integer              |           | not null |
 area   | character varying(4) |           | not null |
 tariff | character varying(4) |           | not null |
```