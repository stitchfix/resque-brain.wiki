Resque comes with two back-ends in addition to the default `Failure` one.  This details why you should not use them.

## Airbrake

The Airbrake backend could be used as an alerting system.  You should not do this, for two reasons:

* You cannot re-try the failures unless you configure the `Multiple` back-end
* Airbrake will notify you of every failure as it happens, except when it detects duplicates, which it is not very good at.

In essence, coupling what jobs have failed from how you are notified has very little benefit.  Your jobs should be designed to retry, so you'll want to know about them and retry them.  Further, Airbrake's duplicate detection is extremely poor, and you will either get many notifications if your jobs fail repeatedly (annoying), or you will get no notifications when new failures occur (potentially business-destroying).

It is trivial to get notified on the size of your failed queues (see [[Monitoring and Alerting]]).

Don't use the Airbrake backend.

## Redis Multi Queue

The default backend puts all failures in one failed queue.  The "multi queue" puts failures in a queue based on the queue the job was originally queued to.  So, if you have three queues, you'll have three failure queues.

Ostensibly, this back-end is to make it easier to manage your failed queue, when you have many many failures, and different groups involved in their resolution.

In my opinion, this is a situation you should avoid.  You want empty failed queues, always, and you want failed jobs to be dealt with quickly.  You should *never* be in a situation where have to comb through weeks-old failures.  

I'm personally intimately familiar with why this back-end exists, and I believe the problem it solves is one you should avoid in other ways.  Such as [[running one resque per app|Why Run Multiple Resques?]] and having a solid [culture of monitoring & alerting](http://technology.stitchfix.com/blog/2013/12/10/startup-engineering-team-super-powers/).

Do not use the multi-queue backend, **especially** if you are starting out or setting this all up from scratch.  Create a culture of a clean failed queue.