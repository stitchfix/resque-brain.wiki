Getting Resque Brain up and running requires three steps (and a few optional ones):

1. Deploy it somewhere
2. Tell it how to find the Resque instances
3. Configure HTTP Auth
4. (optional) Adjust how long a job runs before it's been running "too long"
5. (optional) set up monitoring tasks

## Deploy Resque Brain

Resque Brain is a vanilla Rails app that requires **no database**.  It deploys as-is to Heroku, so it should be friendly to your environment.  As there are many possible configurations, I can't help with your specific set up.  The only requirements are access to UNIX-style environment variables (and access to the Redis' powering your Resques).

The current repo has a Unicorn configuration, but Unicorn is not required.

## Tell Resque Brain How To Find Resque Instances

Configuration is very simple:

1. Set the environment variable `RESQUE_BRAIN_INSTANCES` to a comma-delimited list of Resque names.  These names can be anything, but it's recommended that they not have spaces.  These names **will** show up in the UI, so make sure they make sense.
2. For each Resque you listed, set an environment variable `RESQUE_BRAIN_INSTANCES_resqueName` to the URL to connect to that Resque's Redis.

### Example

Suppose you have two Resques, one for your public website and one for your back-end admin console.  Suppose that both Redis instances are on the same machine (10.0.1.1), with the public website's on port 6379 and the admin console's on port 6345.  Let's also suppose that the admin console is using database 2 instead of the default of database 0.

```
RESQUE_BRAIN_INSTANCES=admin,www
RESQUE_BRAIN_INSTANCES_admin=redis://10.0.1.1:6379
RESQUE_BRAIN_INSTANCES_www=redis://10.0.1.1:6345/2
```

You'll need to restart the app if you change these, as they are read on startup only.

## Configure HTTP Auth

Currently, Resque Brain uses HTTP Auth to restrict access.  Since Resque Brain exposes destructive actions (and possibly proprietary data via your job payloads), you should restrict access to it.

Out of the box, it's configured to use HTTP Auth.  The username and password are configured via two environment variables:

* `HTTP_AUTH_USERNAME` - username
* `HTTP_AUTH_PASSWORD` - password

I realize this kinda sucks, but was the simplest thing to do and should at least work for anyone.

## Adjust how long a job runs before it's been running "too long"

By default, a job running for more than an hour is considered to be running for "too long".  While Resque Brain might someday allow configuring this per resque or even per job, right now it's global to all Resques.

You can change this by setting the environment variable `RESQUE_BRAIN_STALE_WORKER_SECONDS`:

```
RESQUE_BRAIN_STALE_WORKER_SECONDS=7200 # 2 hours
```

## Set Up Monitoring Tasks

Currently, Resque Brain can be monitored by running rake tasks that log information that can be consumed by Librato.  You could certainly consume these messages yourself, or write custom notifiers (see [[Monitoring and Alerting]]).

The tasks are:

* `rake monitor:failed` - Check the number of failed jobs and stat the results to the log in a way Librato can understand
* `rake monitor:queue_sizes` - Stat the sizes of all queues to the log in a way Librato can understand
* `rake monitor:stale_workers` - Check the number of stale workers and stat the results to the log in a way Librato can understand

Again, arranging for these tasks to run depends on your environment.  I would be careful running them as frequently as once per minute as it's possible they might take longer than that to run, especially if you have an active Resque.  We run these every 10 minutes and that works well.
