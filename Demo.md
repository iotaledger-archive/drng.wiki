To learn and check out how our dRNG works, we provide a docker-based demo under the `demo` folder.

You can start the demo by running the script `run.sh` (make sure it's executable by running `chmod +x run.sh` first):
```bash
./run.sh
```

The demo will start a network composed of a GoShimmer entry node, a GoShimmer peer and 5 drand nodes.

You can see the generated randomness (every 10 seconds) via the GoShimmer node dashboard (e.g., http://localhost:8081/drng).