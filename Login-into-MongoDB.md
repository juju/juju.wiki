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

The following script will SSH to a controller machine and start a mongo shell. It optionally takes the machine to connect to and the model name (defaulting to machine "0" in the model named "controller"). Use `juju switch` to ensure the desired controller is selected.

```
#!/bin/bash

machine=${1:-0}
model=${2:-controller}

read -d '' -r cmds <<'EOF'
conf=/var/lib/juju/agents/machine-*/agent.conf
user=`sudo grep tag $conf | cut -d' ' -f2`
password=`sudo grep statepassword $conf | cut -d' ' -f2`
/usr/lib/juju/mongo*/bin/mongo 127.0.0.1:37017/juju --authenticationDatabase admin --ssl --sslAllowInvalidCertificates --username "$user" --password "$password"
EOF

juju ssh -m $model $machine "$cmds"
```
