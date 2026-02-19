# Common Grant Vs Local Grant

## Privilege Management:

Privilege = What a user is allowed to do in the database.

* Privilege management has been classified into 2 sub divisions. They are:
1.  Grants
2.  Roles 

# Grants

* oracle12c have two variant of grants.

## there are 2 types of grants

1) Common grants
2) Local grants

## Common grants:
* A privilege granted to a common user that is available in ALL containers (Root + all PDBs).
* When you grant a privilege to a common user from the ROOT container using

`CONTAINER=ALL`

* That privilege becomes available in:
  * CDB$ROOT
  * All existing PDBs
  * Future PDBs

**This is called Common Grant.**

## CDB level Grant

<img width="575" height="103" alt="image" src="https://github.com/user-attachments/assets/7cf09d39-cf20-4f0a-bd0d-c78d6e78c946" />

<img width="780" height="103" alt="image" src="https://github.com/user-attachments/assets/ced69b08-6def-47a7-93e1-a385eaeff761" />

<img width="1101" height="188" alt="image" src="https://github.com/user-attachments/assets/6465dd9e-8572-43c8-8ba9-e5dcd0eace97" />

## With container class

<img width="1106" height="275" alt="image" src="https://github.com/user-attachments/assets/2be68192-6424-4ce9-bb93-eab51c38bbe7" />


###  _Note: Common grants cannot be revoke in PDB level._

<img width="792" height="144" alt="image" src="https://github.com/user-attachments/assets/50068803-b6d5-4123-abbe-d0a4898ca543" />
<img width="785" height="163" alt="image" src="https://github.com/user-attachments/assets/334018f6-d5fe-434a-a62a-25fee86b209f" />
<img width="773" height="166" alt="image" src="https://github.com/user-attachments/assets/dab56c1e-9055-4ce3-ae7e-46e15440d255" />

## Local grants: 

* Local grant will be applicable on the particular PDB level even though user is common. 
* Local Grant means a privilege that is given only inside one specific PDB (Pluggable Database).
* It does NOT apply to other PDBs.

<img width="1157" height="188" alt="image" src="https://github.com/user-attachments/assets/e66ea9a9-8110-4d61-90e9-d550f00e444b" />
<img width="601" height="113" alt="image" src="https://github.com/user-attachments/assets/1ba6476b-8d47-4c39-9365-db5e332adcdb" />
<img width="1117" height="173" alt="image" src="https://github.com/user-attachments/assets/bb788a15-5abd-45e6-8bf3-c8fb77150fd9" />










