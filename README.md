# Linux kurssi

```bash
sudo apt install rsync
```

Create two SSH keys: one private and one public.

```bash
sudo ssh-keygen -t ed25519 -f /root/.ssh/sync_ed25519 -N ""
```

Copy the public SSH key into this file:

```bash
nano /home/ubuntu/.ssh/authorized_keys
```

Test rsync:

```bash
sudo rsync -avni -e "ssh -i /root/.ssh/sync_ed25519" ubuntu@192.168.1.47:/var/www/html/ /var/www/html/
```

Transfer rsync:

```bash
sudo rsync -avi -e "ssh -i /root/.ssh/sync_ed25519" ubuntu@192.168.1.10:/var/www/html/ /var/www/html/
```

#### Hourly website backup from A to B

Create the backup folder:

```bash
sudo mkdir -p /var/backups/www
```

Change ownership:

```bash
sudo chown root:root /var/backups/www
```

Grant root full access:

```bash
sudo chmod 700 /var/backups/www
```

Open the root crontab:

```bash
sudo crontab -e
```

The root crontab can contain a line that creates timestamped backups once per hour:

```bash
0 * * * *
```

For testing, use a backup every two minutes:

```bash
*/2 * * * *
```

After testing, I changed it back to `0 * * * *`.

Test results here:

```bash
sudo cat /var/log/www-backup.log
```

```text
2026-11-21-18-44
2026-11-21-18-46
```

Copy a backup for restoration testing:

```bash
sudo cp /var/backups/www/html_2026-11-21_18-46/index.nginx-debian.html /tmp/restore-test/
```

```bash
ls -la /tmp/restore-test/
```

```text
total 4
drwxrwxr-x  2 ubuntu ubuntu   60 Nov 21 18:54 .
drwxrwxrwt 13 root   root    260 Nov 21 18:49 ..
-rw-------  1 root   root   1442 Nov 21 18:54 index.nginx-debian.html
```

- Restore test was successful
