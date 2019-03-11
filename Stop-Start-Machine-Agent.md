# Stop Machine Agent
From `/var/lib/juju/tools/machine-*`, run:

## `xenial` and later series

<table>
<tr><th>Action</th><th>Command</th></tr>
<tr><td>Start</td><td><code>sudo <b>systemctl start</b> jujud-machine-*</code></td></tr>
<tr><td>Stop</td><td><code>sudo <b>systemctl stop</b> jujud-machine-*</code></td></tr>
</table>

## `trusty`

<table>
<tr><th>Action</th><th>Command</th></tr>
<tr><td>Start</td><td><code>sudo <b>start</b> jujud-machine-*</code></td></tr>
<tr><td>Stop</td><td><code>sudo <b>stop</b> jujud-machine-*</code></td></tr>
</table>
