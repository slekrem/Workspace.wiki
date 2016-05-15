### Update and Upgrade 

```sh
$ sudo apt-get update
$ sudo apt-get dist-upgrade
```

### Backup

```sh
$ sudo tar -c -v -p -z -f /tmp/backup-system-datum.tar.gz --exclude=/mnt/* --exclude=/tmp/* --exclude=/proc/* --exclude=/sys/* /
```