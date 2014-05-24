Because Resque myopically hard-codes a single Ruby VM-wide instance of Redis for its operations, *and* because killing a worker will run failure hooks, which could depend on that instance, resque-brain cannot safely kill a worker.

## How it works in Resque

Here's the code for when you unregister a worker:

```ruby
def unregister_worker(exception = nil)
  # If we're still processing a job, make sure it gets logged as a
  # failure.
  if (hash = processing) && !hash.empty?
    job = Job.new(hash['queue'], hash['payload'])
    job.data_store = data_store
    # Ensure the proper worker is attached to this job, even if
    # it's not the precise instance that died.
    job.worker = self
    job.fail(exception || DirtyExit.new)
  end

  data_store.unregister_worker(self) do
    Stat.clear("processed:#{self}")
    Stat.clear("failed:#{self}")
  end
end
```

This part is OK for resque-brain, because `Resque::DataStore` is set up to allow this to work.  Even setting `job.data_store = data_store` seems like it will work.

Here's the code in `Job` for `fail`:

```ruby
def fail(exception)
  run_failure_hooks(exception)
  Failure.create \
    :payload   => payload,
    :exception => exception,
    :worker    => worker,
    :queue     => queue
end
```
