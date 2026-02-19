# How to Startup/Shutdown PDB’s ?

The way we used to start and stop an Oracle database before Oracle 12c, when there was no Multitenant architecture (no CDB/PDB concept).

## Shutdown Command

* SHUTDOWN NORMAL
* SHUTDOWN IMMEDIATE
* SHUTDOWN ABORT
* Startup Command

## STARTUP
* STARTUP NOMOUNT
* STARTUP MOUNT


# What happen when we execute shutdown immediate at CDB?

* If we use one of these traditional shutdown methods at the container database (CDB) layer, we will bring down the CDB and the associated PDBs under it.

`select instance_name from v$instance;`

<img width="477" height="96" alt="image" src="https://github.com/user-attachments/assets/528ef16d-9f6a-408b-b099-cb76f30c887c" />

`show con_name;`

<img width="394" height="101" alt="image" src="https://github.com/user-attachments/assets/f785277d-6a0d-4246-8819-028f20593e73" />

`shutdown immediate;`

`alter session set container=PDB1;`

<img width="557" height="230" alt="image" src="https://github.com/user-attachments/assets/c0f35b06-dda8-4476-8e80-966174fc6e22" />


# How to shutdown individual PDB?

`SELECT NAME,OPEN_MODE from v$PDBS;`

<img width="569" height="117" alt="image" src="https://github.com/user-attachments/assets/77e60033-ccf0-429d-be57-5afb55dfce34" />

`ALTER SESSION SET CONTAINER=ORCL_PDB;`

`show pdbs`

`shu immediate`

`SELECT NAME,OPEN_MODE from v$PDBS;`

<img width="669" height="269" alt="image" src="https://github.com/user-attachments/assets/5f597d96-7aac-471f-bd55-3c3fcbdb69ee" />


##  _ALTERNATE WAY_

`SELECT NAME,OPEN_MODE from v$PDBS;`

<img width="605" height="90" alt="image" src="https://github.com/user-attachments/assets/e04d3661-4e60-4127-b7d5-b9f426816afb" />

`alter pluggable database ORCL_PDB CLOSE;`

`SELECT NAME,OPEN_MODE from v$PDBS;`

<img width="508" height="133" alt="image" src="https://github.com/user-attachments/assets/9629a1a0-b290-4388-8d90-76b47e67bf72" />

## We can also use close immediate clause as below:

`alter pluggable database ORCL_PDB close IMMEDIATE;`

<img width="597" height="150" alt="image" src="https://github.com/user-attachments/assets/82efe756-4d62-4807-8603-064a836dec78" />


# How can we startup a single PDB if needed?

* There are two different ways to startup PDB.

`select con_id, name, open_mode from v$pdbs;`

<img width="713" height="97" alt="image" src="https://github.com/user-attachments/assets/001eb986-cda5-48d8-bdfa-a03fd749b2bf" />

`alter pluggable database ORCL_PDB open;`

`select con_id, name, open_mode from v$pdbs;`

<img width="690" height="114" alt="image" src="https://github.com/user-attachments/assets/545f2f11-2b5a-4795-ba39-71c7cc341d6c" />


# Open PDB in restricted mode
`alter pluggable database ORCL_PDB open restricted;`

`SELECT NAME,OPEN_MODE,RESTRICTED from v$PDBS;`

<img width="626" height="112" alt="image" src="https://github.com/user-attachments/assets/4bbd6d6a-e1ed-484d-8d1b-a18cffaaa89b" />


# Open PDB with force option

`alter pluggable database ORCL_PDB open FORCE;`

`SELECT NAME,OPEN_MODE,RESTRICTED from v$PDBS;`

<img width="554" height="112" alt="image" src="https://github.com/user-attachments/assets/87cfc040-1a6c-4c5a-9fd4-3f55047a3bb6" />

# We can also open PDB in upgrade mode

`alter pluggable database ORCL_PDB open UPGRADE;`

<img width="612" height="112" alt="image" src="https://github.com/user-attachments/assets/287a64d6-df56-4ae2-a43b-2f078d24510a" />















