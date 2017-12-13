The `test.go` contains the test for the alerting logic. To launch it, just pass the `-test` flag to the application command.

This test does not make use of configuration file : it simulate on its own a real-world situation. It creates a local webserver on `:8080` and start to watch it every 1 second and compute availability metric, specifying we want to use the alerting hook with a 50% threshold.

The hook returns a string for this testing purpose. When it returns nothing it means nothing happened. When it returns `unavailable`, it means a website just became unavailable. When it returns `recovered`, it means a website just recovered. The test checks that values.

After 2 seconds, the test shutdown the local server. At this point, the hook should detect the problem (availability = 33%). After 2 seconds again, the test restarts the local server. The hook should detect that the server recovered (availability > 50%).

If the test is successful a message is printed is console. Console should also show hooks logging.