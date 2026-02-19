# ASM Day to Day Life Scripts :------------------

## _To identify the number of diskgroup ,status from below query._

`select group_number,name from v$asm_diskgroup;`

<img width="646" height="142" alt="image" src="https://github.com/user-attachments/assets/76fffb04-a040-4d49-92a0-cc5f451ee2c2" />

`select group_number, name, state, type from v$asm_diskgroup;`

<img width="832" height="139" alt="image" src="https://github.com/user-attachments/assets/0d5796a2-d247-4aea-a0d5-df3f4170188e" />


## Size of ASM Diskgroup 

<pre>
SELECT
    NAME,
    STATE,
    TYPE,
    ROUND(TOTAL_MB / 1024, 2) AS "SIZE_GB",
    ROUND(FREE_MB / 1024, 2) AS "AVAILABLE_GB",
    CASE
        WHEN TOTAL_MB = 0 THEN 0
        ELSE ROUND((TOTAL_MB - FREE_MB) / TOTAL_MB * 100, 2)
    END AS "USED%"
FROM
    v$asm_diskgroup;`
</pre>

<img width="908" height="388" alt="image" src="https://github.com/user-attachments/assets/7be44f38-25cc-4899-9861-859ee05a2ed8" />

## Check Diskgroup online/offline Status from OS Prompt


<img width="565" height="91" alt="image" src="https://github.com/user-attachments/assets/c6082628-11a6-4152-a4ce-515f0986cd39" />

`crsctl stat res -t`

<img width="794" height="522" alt="image" src="https://github.com/user-attachments/assets/5c6ba037-6104-43f9-8e4c-8e7bffe30355" />


## Check Datafile, Controlfile, Logfile existence in respective Diskgroup.

`select distinct regexp_substr(name,'+.*\/') from v$datafile;`

<img width="861" height="152" alt="image" src="https://github.com/user-attachments/assets/9e7b87f4-634b-42a6-88a2-8bde17aaeb9a" />

`select distinct regexp_substr(member,'+.*\/') from v$logfile;`

<img width="887" height="126" alt="image" src="https://github.com/user-attachments/assets/bb25cfd8-761c-4a1a-8e85-3c9dec40de21" />


`select distinct regexp_substr(name,'+.*\/') from v$tempfile;`

<img width="898" height="150" alt="image" src="https://github.com/user-attachments/assets/ff39e016-a311-4739-b087-5a082329f759" />

## Check the compatibility version for below diskgroup.

`SELECT name AS diskgroup, substr(compatibility,1,12) AS asm_compat,substr(database_compatibility,1,12) AS db_compat FROM V$ASM_DISKGROUP;`

<img width="1220" height="146" alt="image" src="https://github.com/user-attachments/assets/91ac9090-a59c-4685-b343-b2f6753589d3" />


## Change ASM Compatibility to 18.0.0.0.0.

<pre>
	
select 'alter diskgroup '|| name ||' set attribute '||''''||'compatible.asm'||''''||'='||''''||'18.0.0.0.0'';' from v$asm_diskgroup where COMPATIBILITY not like '18.%' and COMPATIBILITY not like '19.%';
</pre>

## ASM_DISKSTRING



# ASMCMD Commands

`cd`	Changes the current directory to the specified directory

`du`	Displays the total disk space occupied by ASM files

`find`	Lists the paths of all name under the specified directory

`ls +DATA/P9494`	Lists the contents of an ASM directory

`lsct`	Lists information about current ASM clients

`lsdg`	Lists all disk groups and their attributes

`mkalias`	Creates an alias for a system generated filename

`mkdir`	Creates ASM directories

`pwd`	Displays the path of the current ASM directory

`rm or rm -f`	Deletes the specified ASM files or directories

`rmalias`	Deletes the specified alias

`lsdsk`	Lists disks visible to ASM

`md_backup`	Creates a backup of all of the mounted disk groups

`md_restore`	Restores disk groups from a backup

`mkalias`	Creates an alias for system generated filenames

`remap`	Repairs a range of physical blocks on a disk

`cp`	Copies files into and out of ASM


# ASMLIB Commands

`/etc/init.d/oracleasm start`

`/etc/init.d/oracleasm stop`

`/etc/init.d/oracleasm restart`

`/etc/init.d/oracleasm configure`

`/etc/init.d/oracleasm status`

`/etc/init.d/oracleasm enable`

`/etc/init.d/oracleasm disable`

`/etc/init.d/oracleasm listdisks`

`/etc/init.d/oracleasm deletedisk`

`/etc/init.d/oracleasm scandisks`

`/etc/init.d/oracleasm querydisk`

`/dev/sdd1`

`/etc/init.d/oracleasm createdisk VOL1 /dev/sdb1`

`/etc/init.d/oracleasm renamedisk`

`/dev/sdb1 VOL1`


# ASM Dictionary Views

`v$asm_alias`

Lists all aliases in all currently mounted diskgroups

`v$asm_client`

Lists all the databases currently accessing the diskgroups

`v$asm_disk`

Lists all the disks discovered by the ASM instance

`v$asm_diskgroup`

Lists all the diskgroups discovered by the ASM instance

`v$asm_file`

Lists all files that belong to diskgroups mounted by the ASM instance.

`v$asm_operation`

Reports information & Rebalance activity about current active operations.

`v$asm_template`

Lists all the templates currently mounted by the ASM instance.

`v$asm_diskgroup_stat`

Same as v$asm_diskgroup but does discover new diskgroups.

`v$asm_disk_stat`

Same as v$asm_disk but does not discover new disks.














