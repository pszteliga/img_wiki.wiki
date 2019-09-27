[Version lower than 3.2.7.X](https://github.com/pszteliga/img_wiki/wiki/Nearline-Archiving-Configuration/_edit#old_version)

# Enabling Nearline Archiving requires changes in NearlineArchivingJob, NASStorage and documents workspace.

Please change the default schedule for nearline archiving.  All new installations (THPG, ATLAN, WMC..)  should be setup with the archive job running off-peek hours 8pm-4am. Existing clients we will evaluate and change on case by case basis.​​
​

Additionally please make note that there differences in cofiguriation of Nearli​ne Archiving betwien Softmedia 3.2.7.+ and lower. ​​​
 

Before setting Nearline Archiving there is need to check if imgarch! is working.  ​​
 To check this there is need to run:
imgarch!
and check if there are no erros. Script should return usage options if is properly configured. If it's not then 
Please uncomment "#IMGARCH_HOST=..." line in the 
USERD/.shared_environment file 
If there is still something wrong then TASK should be send to SLAVA as he is responsible to configure imgarch! to be working on requested environment.
 
When imgarch! is up and running we may start to configure NearlineArchiving.
_______________________________________________________________________________________________________________________________________________________________________________________________

# [SoftMedia lower than 3.2.7.X](#old_version)

## Setting NASStorage​ instead of NearlineDB for workspace 'documents' ​
Documents processed by Nearline Archinvig will be stored by NearlineArchivingJob on the filesystem not in DB and when needed they will be using NASStorage to get content.
## Configuring NASStorage. ​​
NASStorage needs to be activated if it's not and Silo Parameters needs to be set:
Protocol=ssh://
UserName=$NAS_USER
Path=$NAS_PATH
Please remember that UserName and Path are exapandable parameters.
 

Additionally there is need to add values for NAS_USER and NAS_PATH in IMW_ENVIRONMNET. For example:
INSERT INTO IMW_ENVIRONMENT (IENV_NAME, IENV_VALUE) VALUES ('NAS_USER', 't2scc');
INSERT INTO IMW_ENVIRONMENT (IENV_NAME, IENV_VALUE) VALUES ('NAS_PATH', 'ahsapp1:22/etc/scc/Run! -L ${UserName} imgarch!');

 
Configuring NearlineArchivingJob​​.
documents_nearline_archiver job should be set to Active, Scheduled and Logged
Job Priority:Low
System Type:AUX
Workspace:documents
 
Schedule may be dependent on client. Sample bellow :
scheduleType=MinutePeriod
inverval=15
delay=30
startTime=2200
endTime=400

 Job Properties are also dependent on Client. For example:
DAYS=3
stamp_name=ARCHIVING_STAMP_DOCUMENTS
tempDir=/tmp/NASTemp_$ENVIRO_NAME​
GET_SQL=SELECT DISTINCT l.* FROM imw_location l, imw_document d, imw_document_version v WHERE l.iloc_status='O' AND l.ILOC_RELATED_ID is null AND l.iloc_docid=d.idoc_recid AND v.idvr_docid=d.idoc_recid AND l.iloc_ver_created=v.idvr_version AND d.IDOC_DATE <= To_Number(to_char((SYSDATE - #DAYS_OLD#), 'YYYYMMDD')) order by l.iloc_docid ASC
 
To how many documents are to process please use:
 
select count(1) from (GET_SQL);
 
To use this query #DAYS_OLD# to a value from DAYS parameter. For example:
 
select count(1) from ( SELECT DISTINCT l.* FROM imw_location l, imw_document d, imw_document_version v WHERE l.iloc_status='O' AND l.ILOC_RELATED_ID is null AND l.iloc_docid=d.idoc_recid AND v.idvr_docid=d.idoc_recid AND l.iloc_ver_created=v.idvr_version AND d.IDOC_DATE <= To_Number(to_char((SYSDATE - #DAYS_OLD#), 'YYYYMMDD')) order by l.iloc_docid ASC );
 
Configuring ConsistencyMonitorJob​​​.
Job Definition Class: com.scc.img.documentmanager.jobs.monitoring.StorageConsistencyMonitoringJob
Job should be set to Active, Scheduled and Logged
Job Priority:Low
System Type:AUX
Workspace:documents
 
Schedule may be dependent on client. Sample bellow :
scheduleType=MinutePeriod
inverval=240
delay=0
startTime=2200
endTime=200

 Job Properties are also dependent on Client. For example:
maxPerRun=10000
 
 
 Some tips and commands that allows to check NearlineArchiving is working properly
 

SQLs:
select count(1) from imw_location where iloc_status='N';   

Files stored:​​
ahsapp1:/UT2/db/IMGARCH> find . -name *mrg
./0/0/0/0/0/0/0/1/R/00000001RD.0.mrg
./0/0/0/0/0/0/0/1/R/00000001RF.0.mrg
./0/0/0/0/0/0/0/1/R/00000001RH.0.mrg​
 

 


​_______________________________________________________________________________________________________________________________________________________________________________________________​​​
​​​​
# SoftMedia 3.2.7.X​​​ and higher​​
​
Configuring NASStorage. ​​
NASStorage needs to be activated if it's not and Silo Parameters needs to be set:
Code=NASStorage
Description=Nearline NAS
Class Name=com.scc.img.documentmanager.workspaces.storageadapters.nasstorage.NASStorageAdapter
Storage Type=Nearline​

Protocol=ssh://
UserName=$NAS_USER
Path=$NAS_PATH
 

Additionally there is need to add values for NAS_USER and NAS_PATH in IMW_ENVIRONMNET. For example:
INSERT INTO IMW_ENVIRONMENT (IENV_NAME, IENV_VALUE) VALUES ('NAS_USER', 't2scc');
INSERT INTO IMW_ENVIRONMENT (IENV_NAME, IENV_VALUE) VALUES ('NAS_PATH', 'ahsapp1:22/etc/scc/Run! -L ${UserName} imgarch!');
 

NASStorage may be aslo configured to use smb instead of ssh:
UserName: $NAS_CIFS_USER
Password: $NAS_CIFS_PASS
Path: $NAS_CIFS_PATH
Domain: TEXAS (we can check it on support PC).
Protocol: smb://
JCIFS: jcifs.smb.client.disablePlainTextPasswords|false
 
Then we need to add those $ parameters to IMW_ENVIRONMENT:
INSERT INTO IMW_ENVIRONMENT (IENV_NAME, IENV_VALUE) VALUES ('NAS_CIFS_USER', 's~scctest');
INSERT INTO IMW_ENVIRONMENT (IENV_NAME, IENV_VALUE) VALUES ('NAS_CIFS_PASS', 'Texash3@lth!');
INSERT INTO IMW_ENVIRONMENT (IENV_NAME, IENV_VALUE) VALUES ('NAS_CIFS_PATH', 'thrnas01//thpg_lis/Test');
 
Configuring NearlineArchivingJob​​.
Code=documents_nearline_archiver
Job Definition Class=com.scc.img.documentmanager.jobs.archiving.NearlineArchivingJob
Description​=NearlineArchiving​

documents_nearline_archiver job should be set to Active, Scheduled and Logged
Job Priority:Low
System Type:AUX
Workspace:documents
 
Schedule may be dependent on client. Sample bellow :
scheduleType=MinutePeriod
inverval=5
delay=30
startTime=2000
endTime=800

 Job Properties are also dependent on Client. For example:
DAYS=3
stamp_name=ARCHIVING_STAMP_DOCUMENTS
GET_SQL=SELECT DISTINCT l.* FROM imw_location l, imw_document d, imw_document_version v WHERE iloc_status in ('O','A') and iloc_silo in ('M','H') AND l.ILOC_RELATED_ID is null AND l.iloc_docid=d.idoc_recid AND v.idvr_docid=d.idoc_recid  and d.idoc_status <>'D'  AND l.iloc_ver_created=v.idvr_version AND d.IDOC_DATE <= To_Number(to_char((SYSDATE - #DAYS_OLD#), 'YYYYMMDD')) order by l.iloc_docid ASC
Destination=NASStorage

Please make sure that on 3.2.7.1 and higher GET_SQL does ​have OnlineTimeToLive inside.​​​​
 
 SELECT DISTINCT l.* FROM imw_location l, imw_document d, imw_document_version v WHERE iloc_status in ('O','A') and iloc_silo in ('M','H') AND l.ILOC_RELATED_ID is null AND l.iloc_docid=d.idoc_recid AND v.idvr_docid=d.idoc_recid AND l.iloc_ver_created=v.idvr_version AND d.IDOC_DATE
<= To_Number(to_char(SYSDATE -((SELECT Nvl(MAX(ic.IUCG_ONLINE_TTL),#DAYS_OLD#) FROM ims_category ic WHERE ic.IUCG_CODE = d.idoc_category)),'YYYYMMDD')) order by l.iloc_docid ASC​

When above query work to long (more than 3-5s) use the below sql:

SELECT DISTINCT l.* FROM imw_location l WHERE iloc_status in ('O','A') and iloc_silo in ('M','H') AND l.ILOC_RELATED_ID is null AND exists (select 1 from imw_document d where l.iloc_docid=d.idoc_recid and d.IDOC_STATUS <> 'D' AND d.IDOC_DATE <= To_Number(to_char(SYSDATE - #DAYS_OLD#,'YYYYMMDD')) ) order by l.iloc_docid ASC​​

 
To know how many documents are to process please use:
 
select count(1) from (GET_SQL);
 
To use this query #DAYS_OLD# to a value from DAYS parameter. For example:
 
select count(1) from ( SELECT DISTINCT l.* FROM imw_location l, imw_document d, imw_document_version v WHERE iloc_status in ('O','A') and iloc_silo in ('M','H') AND l.ILOC_RELATED_ID is null AND l.iloc_docid=d.idoc_recid AND v.idvr_docid=d.idoc_recid AND l.iloc_ver_created=v.idvr_version AND d.IDOC_DATE <= To_Number(to_char((SYSDATE - #DAYS_OLD#), 'YYYYMMDD')) order by l.iloc_docid ASC
Destination=NASStorage

​​​​​
Configuring ConsistencyMonitorJob​​​.
Job Definition Class: com.scc.img.documentmanager.workspaces.storageadapters.nasstorage.ConsistencyMonitorJob
Job should be set to Active, Scheduled and Logged
Job Priority:Low
System Type:AUX
Workspace:documents
 
Schedule may be dependent on client. Sample bellow :
scheduleType=MinutePeriod
inverval=240
delay=0
startTime=2200
endTime=201

 Job Properties are also dependent on Client. For example:
maxPerRun=10000
 
 
 Some tips and commands that allows to check NearlineArchiving is working properly
 

SQLs:
select count(1) from imw_location where iloc_status='N';   

Outpur with missing files generated after ConsistencyMonitorJob finished:
$UDIR/SCCsetup/Monitor/.imgarch.missing​
 



Configiring StorageCleanupJob​

Job Definition Class: com.scc.img.documentmanager.jobs.archiving.StorageCleanupJob
Job should be set to Active, Scheduled and Logged
Job Priority:Low
System Type:AUX
Workspace:documents
 
Schedule may be dependent on client. Sample bellow :
scheduleType=MinutePeriod
inverval=10
delay=15
startTime=2000
endTime=800

 Job Properties are also dependent on Client. For example:
DaysOld=14
MaxPerRun=300
VerifyContent=true​​  //this parameter should not be set (default job value for this parameter is false). When setting true please ask Artur Sabik  