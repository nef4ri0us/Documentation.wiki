
### 1. Change all Index Fill factor back to the Microsoft recommended of 100%, unless advised not to by the manufacturer.

```
SELECT DB_NAME() AS Database_Name
, sc.name AS Schema_Name
, o.name AS Table_Name
, o.type_desc
, i.name AS Index_Name
, i.type_desc AS Index_Type
, i.fill_factor
FROM sys.indexes i
INNER JOIN sys.objects o ON i.object_id = o.object_id
INNER JOIN sys.schemas sc ON o.schema_id = sc.schema_id
WHERE i.name IS NOT NULL
AND o.type = 'U'
   and i.fill_factor NOT IN (0,100)
ORDER BY i.fill_factor DESC, o.name



 select distinct 'ALTER INDEX ALL ON ['
   + s.name+ '].['+ o.name+'] REBUILD WITH (FILLFACTOR = 100)' 
   FROM sys.indexes i
INNER JOIN sys.objects o ON i.object_id = o.object_id
INNER JOIN sys.schemas s on o.schema_id = s.schema_id
   where o.type='u' and is_ms_shipped=0
   -- and i.fill_factor = 80
   and i.fill_factor NOT IN (0,100)

```

### 2. Find out what SQL is waiting on: CPU/Memory/Disk etc.




