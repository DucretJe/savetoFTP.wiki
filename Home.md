Welcome to the savetoFTP wiki!

This script as been built to make a full backup of a Wordpress Server.

On the 1st run, it creates a settings.conf file in /etc/apt/WP-save
You have to complete it with your infos

The script will recursively copy the wanted directory into a temporary path (you can custumize it)
Then it will create a backup of your databases in the same place
Then it will compress it and send it to your FTP server

The script checks if the permissions and owner are respected while copying it, and operate checksums at different points of the operation.
