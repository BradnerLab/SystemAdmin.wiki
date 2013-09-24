### Jenkins
* install documented at [misc-2](https://github.com/jdimatteo/misc/issues/2)
* ssh tunneling (great for remote system admin)
    * ssh -L 9001:tod.dfci.harvard.edu:80 harvard
    * http://localhost:9001/jenkins/

### Backups

_Backups are not yet running -- below is the intended and incomplete configuration documentation!_

* weekly incremental backups to /crusader
* mysql backup
* backed up file paths:

| TOD Path | Backup Path |
| --- | --- |
| /ark | /crusader/backup/rdiff-backup/ark/ |
| /raider | /crusader/backup/rdiff-backup/raider |
| /mnt/d0-0/share/bradnerlab/ | /crusader/backup/rdiff-backup/mnt/d0-0/share/bradnerlab/ |
| /ifs/labs/bradner/ | /crusader/backup/rdiff-backup/ifs/labs/bradner/ |
| | /crusader/backup/rdiff-backup |

* background on rdiff-backup: http://www.backupcentral.com/wiki/index.php/Rdiff-backup