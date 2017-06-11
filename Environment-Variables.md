Resque Brain gets its configuration from environment variables.  This page documents them.

## `HTTP_AUTH_PASSWORD`

HTTP Basic Auth Password to get access to Resque Brain's web UI.  Required.  No default value.

## `HTTP_AUTH_USERNAME`

HTTP Basic Auth Username to get access to Resque Brain's web UI.  Required.  No default value.

## `RESQUE_BRAIN_CACHE_RESQUE_CALLS`

If set to the string `true`, cacheable calls to the various Resque instances will be cached for 5 minutes.  Note that manipulation of the failed queue and queuing of scheduled jobs will smartly clear the caches related to those operations.

## `RESQUE_BRAIN_INSTANCES`

Comma delimited list of the names of the Resque instances to monitor.  These names can be anything and will show up in the UI.  Recommend you not use spaces.  Required.  No default value.

## `RESQUE_BRAIN_INSTANCES_XXX`

Where `XXX` is one of the names from `RESQUE_BRAIN_INSTANCES`.  This is the URL to the Redis instance backing the Resque named `XXX`.  The URL has this format:

```
redis://user:pass@host.name:port/database
  ^       ^    ^     ^        ^     ^
  |       |    |     |        |     |
  |       |    |     |        |     \--Redis database number.  Omit if using 0 (the default)
  |       |    |     |        |     
  |       |    |     |        \-- port where Redis is running.  Do not rely on defaults
  |       |    |     |        
  |       |    |     \-- name or ip address of where Redis is running
  |       |    |            
  |       |    \--password to access Redis or blank if none
  |       |        
 static   \--username to access Redis, or blank if none

```

## `RESQUE_BRAIN_STALE_WORKER_SECONDS`

The number of seconds before a job is considered running for "too long" (i.e. the worker running it is considered stale).    Default is 3600 (1 hour)
