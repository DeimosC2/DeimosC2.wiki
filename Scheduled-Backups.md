DeimosC2 supports the backing up of the following files on a scheduled basis:

* Database
* Webserver .CER and .KEY files
* Webserver log files
* Looted data from agents
* Generated webshells

The code for this is located `DeimosC2/c2/lib/archive/archive.go`

In order to set a schedule all you have to do is select the hour you want it to run and the days you want it to run on through the admin page accessible only to administrators.

![Scheduled Backups](https://user-images.githubusercontent.com/10518208/88308257-749f0b00-ccd2-11ea-9012-cb91c2221bce.PNG)

Once this is set the backup zip files will be accessed and downloaded at https://[your ip]:8443/archives which is only accessible by administrators. These zip files can be used to replay an engagement or just kept for historical purposes.