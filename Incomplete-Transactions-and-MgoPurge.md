# Symptom
cannot find transaction ObjectIdHex("..")

# Solution
Before running the tool, please sanity check the system:

1. Shut down machine agents on all state servers [1];
2. Make sure that MongoDB replicaset is in good state [2].

Run the tool on any state server \o/
   ./mgopurge-master <MongoDB password from [2].b for this state server>

You should get output of what the tool is doing. If you encounter any further problems, this output may be of value, please keep it handy.

After the tool is run, restart machine agents [3].

These instructions are adapted from mgopurge original one [4] to cater for HA as well as different series.

***

[1]
On each state server, run:
        sudo stop jujud-machine-* (for trusty)
        sudo systemctl stop jujud-machine-* (for xenial)

I tend to do this from /var/lib/juju/tools/machine-* just to make sure I know what machine I am on.

***

[2]
On each state server:

a. If you do not have a mongodb-clients, please install it by running:
    sudo apt-get install mongodb-clients

b. Get MongoDB password by running:
    sudo grep oldpassword /var/lib/juju/agents/machine-*/agent.conf  | cut -d' ' -f2

c. Login into MongoDB by running:
    mongo 127.0.0.1:37017/juju--authenticationDatabase admin --ssl --username "admin" --password "<password from b. above>"

d. Find out each MongoDB *opinion* on the health and status of replicaset by running:
    rs.status()

There should be one PRIMARY node on one of the state severs and the rest should be SECONDARY.

***

[3]
On each state server, run:
        sudo start jujud-machine-* (for trusty)
        sudo systemctl start jujud-machine-* (for xenial)

As for [1], I tend to do this from /var/lib/juju/tools/machine-* just to make sure I know what machine I am on.

***

[4]
https://github.com/mjs/mgopurge