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

Ostensibly, this back-end solves the problem of having too many failed jobs that are the responsibility of too many different individuals or groups that the entire queue can't just be replayed.  The multi-queue backend is not the best solution to this problem.  In fact, you should avoid this situation entirely.

You want empty failed queues, always, and you want failed jobs to be dealt with quickly.  You should *never* be in a situation where have to comb through weeks-old failures.  

I'm personally familiar with why this back-end exists, but if you can avoid having the need for this, you and your infrastructure will be **far** easier to manage.  If your team **does** have this problem, a better solution is to move to [[running one resque per app|Why Run Multiple Resques?]] and try to evolve a [culture of monitoring & alerting](http://technology.stitchfix.com/blog/2013/12/10/startup-engineering-team-super-powers/).

Do not use the multi-queue backend, **especially** if you are starting out or setting this all up from scratch.  Create a culture of a clean failed queue.