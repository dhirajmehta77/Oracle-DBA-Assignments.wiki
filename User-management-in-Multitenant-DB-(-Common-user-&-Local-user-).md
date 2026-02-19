# COMMON USER

**A common user is a Database user, which perform an activity in all the containers including root container of the CDB.**
 
* A common user can only be created in root container (CDB$ROOT)
* Common username must start with C## prefix.
* While creating a common user, we can’t mention container=CURRENT. Either mention container=ALL.
* It is not recommended to create objects under common user.
* Once we create an common user it will automatically get replicated to the all pdb's.
* Privileges for the common user will vary from the CDB & PDB.


# # How to to Create Common User

`CREATE USER C##ADMIN IDENTIFIED BY password;`


Grant privileges:















