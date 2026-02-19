# How to check Tablespace Utilization in Oracle ?

* Here are some scripts that can assist in monitoring tablespace usage within the database.
##  1st script :-----------------
<pre>
set pages 999
set lines 400
SELECT df.tablespace_name tablespace_name,
 max(df.autoextensible) auto_ext,
 round(df.maxbytes / (1024 * 1024), 2) max_ts_size,
 round((df.bytes - sum(fs.bytes)) / (df.maxbytes) * 100, 2) max_ts_pct_used,
 round(df.bytes / (1024 * 1024), 2) curr_ts_size,
 round((df.bytes - sum(fs.bytes)) / (1024 * 1024), 2) used_ts_size,
 round((df.bytes-sum(fs.bytes)) * 100 / df.bytes, 2) ts_pct_used,
 round(sum(fs.bytes) / (1024 * 1024), 2) free_ts_size,
 nvl(round(sum(fs.bytes) * 100 / df.bytes), 2) ts_pct_free
FROM dba_free_space fs,
 (select tablespace_name,
 sum(bytes) bytes,
 sum(decode(maxbytes, 0, bytes, maxbytes)) maxbytes,
 max(autoextensible) autoextensible
 from dba_data_files
 group by tablespace_name) df
WHERE fs.tablespace_name (+) = df.tablespace_name
GROUP BY df.tablespace_name, df.bytes, df.maxbytes
UNION ALL
SELECT df.tablespace_name tablespace_name,
 max(df.autoextensible) auto_ext,
 round(df.maxbytes / (1024 * 1024), 2) max_ts_size,
 round((df.bytes - sum(fs.bytes)) / (df.maxbytes) * 100, 2) max_ts_pct_used,
 round(df.bytes / (1024 * 1024), 2) curr_ts_size,
 round((df.bytes - sum(fs.bytes)) / (1024 * 1024), 2) used_ts_size,
 round((df.bytes-sum(fs.bytes)) * 100 / df.bytes, 2) ts_pct_used,
 round(sum(fs.bytes) / (1024 * 1024), 2) free_ts_size,
 nvl(round(sum(fs.bytes) * 100 / df.bytes), 2) ts_pct_free
FROM (select tablespace_name, bytes_used bytes
 from V$temp_space_header
 group by tablespace_name, bytes_free, bytes_used) fs,
 (select tablespace_name,
 sum(bytes) bytes,
 sum(decode(maxbytes, 0, bytes, maxbytes)) maxbytes,
 max(autoextensible) autoextensible
 from dba_temp_files
 group by tablespace_name) df
WHERE fs.tablespace_name (+) = df.tablespace_name
GROUP BY df.tablespace_name, df.bytes, df.maxbytes
 40  ORDER BY 4 DESC;

TABLESPACE_NAME                AUT MAX_TS_SIZE MAX_TS_PCT_USED CURR_TS_SIZE USED_TS_SIZE TS_PCT_USED FREE_TS_SIZE TS_PCT_FREE
------------------------------ --- ----------- --------------- ------------ ------------ ----------- ------------ -----------
SYSTEM                         YES    32767.98            2.77          910       906.19       99.58         3.81           0
SYSAUX                         YES    32767.98            1.84          630       602.19       95.59        27.81           4
UNDOTBS1                       YES    32767.98              .1          290        34.31       11.83       255.69          88
USERS                          YES    32767.98             .01            5         2.69       53.75         2.31          46
TEMP                           YES    32767.98               0          130            0           0          130         100

SQL>
</pre> 

<img width="901" height="655" alt="image" src="https://github.com/user-attachments/assets/b8a3f630-5c51-4c67-8029-edf44056263f" />

## 2nd Script :-----------
<pre>
set colsep |
set linesize 100 pages 100 trimspool on numwidth 14
col name format a25
col owner format a15
col "Used (GB)" format a15
col "Free (GB)" format a15
col "(Used) %" format a15
col "Size (M)" format a15
SELECT d.status "Status", d.tablespace_name "Name",
 TO_CHAR(NVL(a.bytes / 1024 / 1024 /1024, 0),'99,999,990.90') "Size (GB)",
 TO_CHAR(NVL(a.bytes - NVL(f.bytes, 0), 0)/1024/1024 /1024,'99999999.99') "Used (GB)",
 TO_CHAR(NVL(f.bytes / 1024 / 1024 /1024, 0),'99,999,990.90') "Free (GB)",
 TO_CHAR(NVL((a.bytes - NVL(f.bytes, 0)) / a.bytes * 100, 0), '990.00') "(Used) %"
 FROM sys.dba_tablespaces d,
 (select tablespace_name, sum(bytes) bytes from dba_data_files group by tablespace_name) a,
 (select tablespace_name, sum(bytes) bytes from dba_free_space group by tablespace_name) f WHERE
 d.tablespace_name = a.tablespace_name(+) AND d.tablespace_name = f.tablespace_name(+) AND NOT
 (d.extent_management like 'LOCAL' AND d.contents like 'TEMPORARY')
UNION ALL
SELECT d.status
 "Status", d.tablespace_name "Name",
 TO_CHAR(NVL(a.bytes / 1024 / 1024 /1024, 0),'99,999,990.90') "Size (GB)",
 TO_CHAR(NVL(t.bytes,0)/1024/1024 /1024,'99999999.99') "Used (GB)",
 TO_CHAR(NVL((a.bytes -NVL(t.bytes, 0)) / 1024 / 1024 /1024, 0),'99,999,990.90') "Free (GB)",
 TO_CHAR(NVL(t.bytes / a.bytes * 100, 0), '990.00') "(Used) %"
 18   FROM sys.dba_tablespaces d,
 (select tablespace_name, sum(bytes) bytes from dba_temp_files group by tablespace_name) a,
 (select tablespace_name, sum(bytes_cached) bytes from v$temp_extent_pool group by tablespace_name) t
 WHERE d.tablespace_name = a.tablespace_name(+) AND d.tablespace_name = t.tablespace_name(+) AND
 22   d.extent_management like 'LOCAL' AND d.contents like 'TEMPORARY';

Status   |Name                     |Size (GB)     |Used (GB)      |Free (GB)      |(Used) %
---------|-------------------------|--------------|---------------|---------------|---------------
ONLINE   |SYSTEM                   |          0.89|         .88   |          0.00 |  99.58
ONLINE   |SYSAUX                   |          0.63|         .59   |          0.04 |  94.09
ONLINE   |UNDOTBS1                 |          0.28|         .03   |          0.25 |  11.83
ONLINE   |USERS                    |          0.00|         .00   |          0.00 |  53.75
ONLINE   |TEMP                     |          0.13|         .38   |         -0.25 | 297.69
</pre>

<img width="960" height="586" alt="image" src="https://github.com/user-attachments/assets/175eb71d-bb52-4880-8693-9c48d81496f1" />

## 3rd Script :------------
* Track all Tablespaces with free space < 10%
<pre>
Select a.tablespace_name,sum(a.tots/1048576) Tot_Size, sum(a.sumb/1024) Tot_Free, sum(a.sumb)*100/sum(a.tots) Pct_Free, ceil((((sum(a.tots) * 15) - (sum(a.sumb)*100))/85 )/1048576) Min_Add
from (select tablespace_name,0 tots,sum(bytes) sumb
from dba_free_space a
group by tablespace_name
union
Select tablespace_name,sum(bytes) tots,0 from dba_data_files
group by tablespace_name) a group by a.tablespace_name
having sum(a.sumb)*100/sum(a.tots) < 10
  9  order by pct_free;

TABLESPACE_NAME               |      TOT_SIZE|      TOT_FREE|      PCT_FREE|       MIN_ADD
------------------------------|--------------|--------------|--------------|--------------
SYSTEM                        |           910|          3904| .418956043956|           157
SYSAUX                        |           640|         38720|   5.908203125|            69
</pre>

<img width="1314" height="242" alt="image" src="https://github.com/user-attachments/assets/fbca17df-fcf6-4c54-a155-f2b13852e8c0" />


## 4th Script :---------
<pre>
set feedback off
set pagesize 70;
set linesize 2000
set head on
COLUMN Tablespace format a25 heading 'Tablespace Name'
COLUMN autoextensible format a11 heading 'AutoExtend'
COLUMN files_in_tablespace format 999 heading 'Files'
COLUMN total_tablespace_space format 99999999 heading 'TotalSpace'
COLUMN total_used_space format 99999999 heading 'UsedSpace'
COLUMN total_tablespace_free_space format 99999999 heading 'FreeSpace'
COLUMN total_used_pct format 9999 heading '%Used'
COLUMN total_free_pct format 9999 heading '%Free'
COLUMN max_size_of_tablespace format 99999999 heading 'ExtendUpto'
COLUM total_auto_used_pct format 999.99 heading 'Max%Used'
COLUMN total_auto_free_pct format 999.99 heading 'Max%Free'
WITH tbs_auto AS
(SELECT DISTINCT tablespace_name, autoextensible
FROM dba_data_files
WHERE autoextensible = 'YES'),
files AS
(SELECT tablespace_name, COUNT (*) tbs_files,
SUM (BYTES/1024/1024) total_tbs_bytes
FROM dba_data_files
GROUP BY tablespace_name),
fragments AS
(SELECT tablespace_name, COUNT (*) tbs_fragments,
SUM (BYTES)/1024/1024 total_tbs_free_bytes,
MAX (BYTES)/1024/1024 max_free_chunk_bytes
FROM dba_free_space
GROUP BY tablespace_name),
AUTOEXTEND AS
(SELECT tablespace_name, SUM (size_to_grow) total_growth_tbs
FROM (SELECT tablespace_name, SUM (maxbytes)/1024/1024 size_to_grow
FROM dba_data_files
WHERE autoextensible = 'YES'
GROUP BY tablespace_name
UNION
SELECT tablespace_name, SUM (BYTES)/1024/1024 size_to_grow
FROM dba_data_files
WHERE autoextensible = 'NO'
GROUP BY tablespace_name)
GROUP BY tablespace_name)
SELECT c.instance_name,a.tablespace_name Tablespace,
CASE tbs_auto.autoextensible
WHEN 'YES'
THEN 'YES'
ELSE 'NO'
END AS autoextensible,
files.tbs_files files_in_tablespace,
 35  files.total_tbs_bytes total_tablespace_space,
(files.total_tbs_bytes - fragments.total_tbs_free_bytes
) total_used_space,
fragments.total_tbs_free_bytes total_tablespace_free_space,
round(( ( (files.total_tbs_bytes - fragments.total_tbs_free_bytes)
/ files.total_tbs_bytes
)
 41   42  * 100
)) total_used_pct,
round(((fragments.total_tbs_free_bytes / files.total_tbs_bytes) * 100
)) total_free_pct
FROM dba_tablespaces a,v$instance c , files, fragments, AUTOEXTEND, tbs_auto
WHERE a.tablespace_name = files.tablespace_name
AND a.tablespace_name = fragments.tablespace_name
AND a.tablespace_name = AUTOEXTEND.tablespace_name
AND a.tablespace_name = tbs_auto.tablespace_name(+)
 51  order by total_free_pct;

INSTANCE_NAME   |Tablespace Name          |AutoExtend |Files|TotalSpace|UsedSpace|FreeSpace|%Used|%Free
----------------|-------------------------|-----------|-----|----------|---------|---------|-----|-----
orcl            |SYSTEM                   |YES        |    1|       910|      906|        4|  100|    0
orcl            |SYSAUX                   |YES        |    1|       640|      602|       38|   94|    6
orcl            |USERS                    |YES        |    1|         5|        3|        2|   54|   46
orcl            |UNDOTBS1                 |YES        |    1|       290|       32|      258|   11|   89
SQL>
</pre>
<img width="788" height="611" alt="image" src="https://github.com/user-attachments/assets/5f6e8e00-db24-4ea1-9caf-e91920adc159" />
<img width="750" height="610" alt="image" src="https://github.com/user-attachments/assets/a1ac4958-f6b4-4e05-9bbb-dc946af91128" />
<img width="996" height="123" alt="image" src="https://github.com/user-attachments/assets/409de3bd-c150-4ab6-8fe5-4c4b284e5547" />

# Check Tablespace Utilization in Multitenant Database

<pre>
SQL> SET LINESIZE 132 PAGESIZE 100
COLUMN con_name FORMAT A15 HEADING "Container|Name"
COLUMN tablespace_name FORMAT A15
COLUMN fsm FORMAT 999,999,999,999 HEADING "Free|Space (MB)"
COLUMN apm FORMAT 999,999,999,999 HEADING "Allocated|Space (MB)"

-- Compute and Break for Summaries
COMPUTE SUM OF fsm apm ON REPORT
BREAK ON REPORT ON con_id ON con_name ON tablespace_name

-- Query to Get Tablespace Utilization
WITH x AS (
    SELECT
        c1.con_id,
        cf1.tablespace_name,
        SUM(cf1.bytes) / 1024 / 1024 AS fsm
    FROM
        cdb_free_space cf1,
        v$containers c1
    WHERE
        cf1.con_id = c1.con_id
    GROUP BY
        c1.con_id,
        cf1.tablespace_name
),
 11   12   13   14   15  y AS (
    SELECT
        c2.con_id,
        cd.tablespace_name,
        SUM(cd.bytes) / 1024 / 1024 AS apm
    FROM
        cdb_data_files cd,
        v$containers c2
    WHERE
        cd.con_id = c2.con_id
    GROUP BY
        c2.con_id,
        cd.tablespace_name
)
SELECT
 28   29   30      x.con_id,
    v.name AS con_name,
    x.tablespace_name,
    x.fsm,
    y.apm
FROM
 33   34   35   36      x,
    y,
    v$containers v
WHERE
    x.con_id = y.con_id
    AND x.tablespace_name = y.tablespace_name
    AND v.con_id = y.con_id
UNION
SELECT
    vc2.con_id,
    vc2.name,
 46   47      tf.tablespace_name,
    NULL AS fsm,
    SUM(tf.bytes) / 1024 / 1024 AS apm
FROM
    v$containers vc2,
    cdb_temp_files tf
WHERE
    vc2.con_id = tf.con_id
GROUP BY
    vc2.con_id,
    vc2.name,
    tf.tablespace_name
ORDER BY
 59   60      1, 2;

              |Container      |               |            Free|       Allocated
        CON_ID|Name           |TABLESPACE_NAME|      Space (MB)|      Space (MB)
--------------|---------------|---------------|----------------|----------------
             1|CDB$ROOT       |SYSAUX         |              38|             640
                              |SYSTEM         |               4|             910
                              |TEMP           |                |             130
                              |UNDOTBS1       |             258|             290
                              |USERS          |               2|               5
             3|ORCL_PDB       |SYSAUX         |              21|             330
                              |SYSTEM         |               8|             270
                              |TEMP           |                |             129
                              |USERS          |               4|               5
**************|***************|***************|----------------|----------------
sum           |               |               |             334|           2,709
</pre>

<img width="679" height="637" alt="image" src="https://github.com/user-attachments/assets/5516533b-3fc8-4c2f-bd44-3ec07e7b01a1" />
<img width="727" height="630" alt="image" src="https://github.com/user-attachments/assets/1479abb3-732c-481d-bb96-36d88a3af7c4" />
<img width="969" height="407" alt="image" src="https://github.com/user-attachments/assets/be649733-b8e4-47cf-bdec-308ccf6e4edb" />





