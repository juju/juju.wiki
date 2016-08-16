If you do not have a mongodb-clients, please install it by running: sudo apt-get install mongodb-clients

Get MongoDB password by running: 

```bash
$ sudo grep oldpassword /var/lib/juju/agents/machine-*/agent.conf | cut -d' ' -f2
```
Login into MongoDB by running: 

```bash
$ mongo 127.0.0.1:37017/juju--authenticationDatabase admin --ssl --username "admin" --password ""
```