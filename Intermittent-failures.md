testing.Clock
=============

testing.Clock fixes everything, except some things.

While working on [lp:1607044](https://bugs.launchpad.net/juju/+bug/1607044) at the September 2016 quality sprint we determined that there are some timing issues when advancing a clock concurrently with relying on it for timing.

```
Take the linked bug above as an example.
           Test creates and starts a
         / worker, https://goo.gl/LQNepS    
        |
        |                    clock.Advance(duration) https://goo.gl/hbpAvp
       /                   / moves time forward.
      |                   |
      |                   |          clock.Advance moves time forward
      |                   |        / concurrently, triggering alarms
      |                   |       | 
      |                   |       |               Happy clock.Advance called  
      |                   |       |             / second, clock.waiting conatains        
      |                   |       |            |  alarm 
      |                   |       |            |            Test passes
      |                   |       |            |          / 
|-----+-------+-----+-----+-------+------------+---------+-----> 
              |     |             |             \
              |     |             |               Worker receives struct on channel
              |     |             |               calls worker function
              |     |              \_worker select loop now 
              |     |                listens on channel with real 
              |     |                [delay](https://goo.gl/RHlfVC)
              |     |
              |      \_first run through loop has zero delay and
              |        immediately fires https://goo.gl/FbJ3KD
              |
              worker sets up a select 
              loop https://goo.gl/FbJ3KD
              listening on <-clock.After(delay)


           Test creates and starts a
         / worker, https://goo.gl/LQNepS    
        |
        |                    clock.Advance(duration) https://goo.gl/hbpAvp
       /                   / moves time forward.
      |                   |
      |                   |         
      |                   |        
      |                   |                       
      |                   |                       Unhappy path clock.Advance happens first        
      |                   |                     / So nothing in clock.waiting when alarms  
      |                   |                    |  notified.
      |                   |                    |                Test times out.
      |                   |                   /              /  
|-----+-------+-----+-----+-------+----------+-+-----------+--->  
              |     |             |             \ 
              |     |             |               worker continues waiting on select    
              |     |             |          
              |     |              \_worker select loop now 
              |     |                listens on channel with real 
              |     |                [delay](https://goo.gl/RHlfVC)
              |     |
              |      \_first run through loop has zero delay and
              |        immediately fires https://goo.gl/FbJ3KD
              |
              worker sets up a select 
              loop https://goo.gl/FbJ3KD
              listening on <-clock.After(delay)
```

