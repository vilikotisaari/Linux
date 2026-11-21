# Linux kurssi

`sudo apt install rsync`

`sudo ssh-keygen -t ed25519 -f /root/.ssh/sync_ed25519 -N ""`
-creating 2ssh keys: one private and one public

`nano /home/ubuntu/.ssh/authorized_keys` - copying ssh file to this file

`sudo rsync -avni -e "ssh -i /root/.ssh/sync_ed25519"  ubuntu@192.168.1.47:/var/www/html/ /var/www/html/` -test

`sudo rsync -avi -e "ssh -i /root/.ssh/sync_ed25519"  \ubuntu@192.168.1.10:/var/www/html/ /var/www/html/` -transfer

#### Hourly website backup from A to B

`sudo mkdir -p /var/backups/www` -creating folder
`sudo chown root:root /var/backups/www` -change ownership
`sudo chmod 700 /var/backups/www` -grant full access to root
`sudo crontab -e` -opens root crontab
Inside root crontab i added line that creates timestamped backups once per hour. At first did a test with 2 backups 
`0 * * * *` -Once per hour
`*/2 * * * *` -"I used this for test" does backup every 2 min changed back to above after test.

Test results here:
`sudo cat /var/log/www-backup.log`
2026-11-21-18-44
2026-11-21-18-46
`sudo cp /var/backups/www/html_2026-11-21_18-46/index.nginx-debian.html /tmp/restore-test/` -copy
`ls -la /tmp/restore-test/`
total 4
drwxrwxr-x  2 ubuntu ubuntu   60 Nov 21 18:54 .
drwxrwxrwt 13 root   root    260 Nov 21 18:49 ..
-rw-------  1 root   root   1442 Nov 21 18:54 index.nginx-debian.html

-restore test was successful
