
On controller machine, run:

mongodump -h 127.0.0.1 --port 37017  --ssl -u admin -p <password> --authenticationDatabase admin --db juju

How to get <password> or mongo client installed on the controller machine, please follow [Login into Mongo](https://github.com/juju/juju/wiki/Login-into-MongoDB)