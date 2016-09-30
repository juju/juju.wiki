testing.Clock
=============

testing.Clock fixes everything, except some things.

While working on [lp:1607044](https://bugs.launchpad.net/juju/+bug/1607044) at the September 2016 quality sprint we determined that there are some timing issues when advancing a clock concurrently with relying on it for timing.

```
Take the linked bug above as an example.
           Test [creates and starts](https://goo.gl/LQNepS) a
         / listener in a [select loop](https://goo.gl/Md5xq6)   
        |
        |                    clock.Advance(duration)
       /                   / [moves time forward](https://goo.gl/hbpAvp)
      |                   |
      |                   |          clock.Advance moves time forward
      |                   |        / simultaneously triggering
      |                   |       |             /
      |                   |       |            |
|-----+-------+-----+-----+-------+------------+------------------>
              |     |              \_worker select loop now 
              |     |                listens on channel with real 
              |     |                [delay](https://goo.gl/RHlfVC)
              |     |
              |      \_first loop has zero delay and
              |        [immediately fires](https://goo.gl/FbJ3KD)
              |
              worker sets up 
             [a select loop](https://goo.gl/FbJ3KD)
              listening on <-clock.After(delay)


|-------------+----------------------------+--------------------------+------------------>
```

