If you do not have a mongodb-clients, please install it by running: sudo apt-get install mongodb-clients

Get MongoDB password by running: 

```bash
$ sudo grep oldpassword /var/lib/juju/agents/machine-*/agent.conf | cut -d' ' -f2
```
Login into MongoDB by running: 

```bash
$ mongo 127.0.0.1:37017/juju--authenticationDatabase admin --ssl --username "admin" --password ""
```

On xenial, juju-mongodb3.2 should include the mongo client, so run it from its installed directory:

```
$ /usr/lib/juju/mongo3.2/bin/mongo 127.0.0.1:37017/juju -u admin -p <password> --sslAllowInvalidCertificates --ssl --authenticationDatabase admin
```