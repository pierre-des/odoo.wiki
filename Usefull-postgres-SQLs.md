* Change the **admin** password to **odoo**
<pre>
UPDATE public.res_users
SET password = '$pbkdf2-sha512$350000$45wT4vw/R4ixtlYqhRCi1A$YW6sAILipOtN7mMAsUj05vkApjkKVnsO97mq2z7qLAwYNV4HEpDjsB/uWUJgmpjW8fsM.5qgj3I8Nm.8CdW5Sw'
WHERE login ='admin'
</pre>

* Kill all connections to db
<pre>
SELECT pg_stat_activity.pid, pg_terminate_backend(pg_stat_activity.pid)
FROM pg_stat_activity
WHERE pg_stat_activity.datname = 'odoo' -- ← change this to your DB
AND pid <> pg_backend_pid()  
</pre>

* Counting all rows in all tables
<pre>SELECT table_schema, table_name, rows_n FROM  
(  
WITH tbl AS  
	  (SELECT table_schema,  TABLE_NAME  
	   FROM information_schema.tables  
	   WHERE TABLE_NAME not like 'pg_%'  
		 AND table_schema in ('public'))  
	SELECT table_schema, TABLE_NAME,  
		   (xpath('/row/c/text()', query_to_xml(format('select count(*) as c from %I.%I', table_schema, TABLE_NAME), FALSE, TRUE, ''))) 
 [1]::text::int AS rows_n  
	FROM tbl  
)X  
WHERE rows_n > 0  
ORDER BY TABLE_NAME  
--ORDER BY rows_n DESC;</code> 