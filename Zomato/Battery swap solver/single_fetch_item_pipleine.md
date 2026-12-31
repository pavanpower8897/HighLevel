Why peiplein client overhead will be high for single fetches ?

Good question. The overhead isn't significantly high; it's just unnecessary additional client-side work when executing a single command.

Let's look at what happens internally.
1. Direct HGETALL
fields, err := s.client.HGetAll(ctx, key).Result()


The client roughly does:
1. Construct the HGETALL command.
2. Write the command to the Redis connection.
3. Read the response.
4. Deserialize the response into a Go map.
5. Return the result.
2. Pipeline with a single HGETALL
pipe := s.client.Pipeline()
cmd := pipe.HGetAll(ctx, key)

err := pipe.Exec(ctx)
fields, err := cmd.Result()


The client additionally needs to:
1. Create a pipeline object.
2. Maintain a command queue.
3. Append the command to the queue.
4. Execute the queued commands.
5. Process pipeline execution and command results.
6. Manage pipeline lifecycle and cleanup.
