# Linux kurssi

`sudo apt install rsync`

`sudo ssh-keygen -t ed25519 -f /root/.ssh/sync_ed25519 -N ""`
-creating 2ssh keys: one private and one public

`nano /home/ubuntu/.ssh/authorized_keys` - copying ssh file to this file

`sudo rsync -avni -e "ssh -i /root/.ssh/sync_ed25519"  ubuntu@192.168.1.47:/var/www/html/ /var/www/html/` -test

`sudo rsync -avi -e "ssh -i /root/.ssh/sync_ed25519"  \ubuntu@192.168.1.10:/var/www/html/ /var/www/html/` -transfer

`*/5 * * * * /usr/bin/flock -n /run/www-sync.lock /usr/bin/rsync -a -e "/usr/bin/ssh -i /root/.ssh/sync_ed25519 -o BatchMode=yes" ubuntu@192.168.1.10:/var/www/html/ /var/www/html/ >> /var/log/www-sync.log 2>&1` -timing "5" min
