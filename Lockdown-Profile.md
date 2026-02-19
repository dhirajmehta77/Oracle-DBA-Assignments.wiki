# Lockdown Profile

*  From 12c onwards we have new feature called lockdown profile to control the PDB level activities. It can be created in CDB container. 
* A Lockdown Profile is a security feature in Oracle Multitenant that restricts certain database features or statements inside a PDB.
   * It is used to control what users can do inside a Pluggable Database (PDB).

In Multitenant architecture:
* One CDB can have multiple PDBs.
* Different applications may run in different PDBs.
* You may want to restrict powerful operations inside some PDBs.

Example:
* Prevent users from executing ALTER SYSTEM
* Disable certain features like UTL_FILE
* Restrict network access
* Lockdown profile helps enforce these restrictions.

# How to create Lockdown profile

`create lockdown profile sha_pvt_profile;`

<img width="491" height="25" alt="image" src="https://github.com/user-attachments/assets/9ca7450c-b125-4f68-bf8b-1c3114a95922" />


`col PROFILE_NAME for a20`

`select PROFILE_NAME,STATUS from dba_lockdown_profiles;`

<img width="704" height="189" alt="image" src="https://github.com/user-attachments/assets/5639a10d-28f1-41e2-b7d3-4125c802c67e" />

## Disable :----  


`alter lockdown profile SHA_PVT_PROFILE disable statement = ('ALTER SYSTEM') clause all except = ('KILL SESSION');`

`select PROFILE_NAME,STATUS from dba_lockdown_profiles;`


<img width="1172" height="224" alt="image" src="https://github.com/user-attachments/assets/63cfb893-48e9-48c3-948d-c98ee5cb3867" />
















