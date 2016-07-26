# Symptom
cannot find transaction ObjectIdHex("..")

# Solution
Before running the tool, please sanity check the system:

1. Shut down machine agents on all state servers: [stop machine agent](https://github.com/juju/juju/wiki/Stop-Start-Machine-Agent);
2. Make sure that MongoDB replicaset is in good state - on each state server, [login into its MongoDB](https://github.com/juju/juju/wiki/Login-into-MongoDB) and find out database *opinion* on the health and status of replicaset by running `rs.status()`. There should be one PRIMARY node on one of the state severs and the rest should be SECONDARY.

Run the [mgopurge tool](https://github.com/juju/juju/wiki/MgoPurgeTool) on any state server. You should get output of what the tool is doing. If you encounter any further problems, this output may be of value, please keep it handy.

After the tool is run, restart machine agents: [start machine agent](https://github.com/juju/juju/wiki/Stop-Start-Machine-Agent).

These instructions are adapted from mgopurge original one to cater for HA as well as different series.




