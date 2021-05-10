ssh pubkey　登録方法

client

```
$ ssh-keygen -t rsa -b 4096 -C "email@address"
$ docker cp id_rsa.pub container_name:/root
```

server(container)

```
$ mkdir ~/.ssh
$ touch ~/.ssh/authorized_keys
$ cat ~/id_rsa.pub >> ~/.ssh/authorized_keys
$ chmod 700 ~/.ssh
$ chmod 600 ~/.ssh/authorized_keys
$ vi /etc/ssh/sshd_config

-以下項目変更-
　PasswordAuthentication no　# password認証off

$ /etc/init.d/ssh restart
```
