All commands should be run from <code>/var/lib/juju/tools/machine-<i>m</i></code>, where <i>m</i> is machine ID somewhere in <code>0..<i>n</i></code>:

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
