# Crontab : RMAN Backup

_Automate RMAN Backup using Shell Script_

## Create directory
* On your database server, create a directory to hold RMAN backups and all related files. All the RMAN backups, logs and backup scripts are kept in one directory.
<img width="667" height="24" alt="image" src="https://github.com/user-attachments/assets/a6f1eeee-cade-429d-8ac7-5fb168e1d733" />

## Create RMAN backup script file

<img width="851" height="25" alt="image" src="https://github.com/user-attachments/assets/2cf8a75f-4eed-4ba6-ba47-14b23fb2cde0" />
<img width="1139" height="629" alt="image" src="https://github.com/user-attachments/assets/164b76b3-cebc-44d1-b071-4a93a8dd00d6" />

## Change the permission 

Give execute permissions on the shell script:

`chmod 775 /u01/rman/full_backup.sh`

<img width="749" height="23" alt="image" src="https://github.com/user-attachments/assets/aacd57d1-b649-4f1a-92f0-ba1ce990648d" />


## Schedule RMAN backup on crontab

Now you can go ahead and schedule the backup under the crontab. For example, we are scheduling backup to trigger at 3 am and 9 pm everyday.

* Step 1: Open crontab

`crontab -e`

<img width="571" height="26" alt="image" src="https://github.com/user-attachments/assets/2b5ab4f0-6277-4232-b474-71f93fb0bb4b" />

* Step 2: Add the Cron Entry

`00 02,20 * * * /u01/rman/full_backup.sh`

<img width="901" height="651" alt="image" src="https://github.com/user-attachments/assets/ea7b1e9b-1c7a-48d5-a4b8-131189bb385d" />

* step 3: Verify Cron Job

`crontab -l`

<img width="738" height="47" alt="image" src="https://github.com/user-attachments/assets/90381b4f-52e0-41f2-9b9e-bb7ef606e6fd" />
















