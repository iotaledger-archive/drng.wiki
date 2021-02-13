Under the folder `Docker`, we provide a `docker-compose` file to run the drand deamon.
By default, the drand image is pulled from the docker-hub repo `angelocapossele/drand:1.1.3`. If instead, you would like to rebuild the image by yourself, we include in the root folder of the repository a `dockerfile`.

The docker-compose file must be updated with some information, specifically:
* `DRAND_PUBLIC_ADDRESS`: must correspond to your public IP and the public reachable port associated to the private listen.
* `goshimmerAPIurl`: must be set to the reachable GoShimmer API endpoint to allow the drand daemon to publish new randomness into the Tangle.
* `instanceID`: must be set to the dRNG instanceID of the specific committee. Reserved values are *1* and *1339* used for the official Pollen and X-Team community-based committee respectively. If you wish to create your own committee, *it must be used a different value*.

For example, a valid configuration would look like:
```yaml
version: '3'

services:
  drand:
    image: angelocapossele/drand:v1.1.4
    container_name: drand
    volumes:
      - ./data:/root/.drand
    ports:
      - "0.0.0.0:1234:8000"
      - "0.0.0.0:1235:8081"
      - "0.0.0.0:1236:1236"
    environment:
      - DRAND_PUBLIC_ADDRESS=95.56.33.22:1234
    entrypoint: /usr/local/bin/entrypoint.sh
    command: start --verbose --private-listen 0.0.0.0:8000 --public-listen 0.0.0.0:8081 --tls-disable --goshimmerAPIurl "http://35.126.87.19:8080" --instanceID 9999 --metrics "0.0.0.0:1236"
    restart: unless-stopped
```

Once the configuration is done, you can start the drand daemon by running the following command from the `Docker` folder:
```bash
docker-compose up -d
```

This will start the docker container and drand will automatically generate a keypair and place it inside the `data/key/` folder.

You can check that your drand container is running by issuing the command: `docker ps`. It should output something like:
```
CONTAINER ID        IMAGE                          COMMAND                  CREATED             STATUS              PORTS                                            NAMES
385a4abe08e4        angelocapossele/drand:v1.1.4    "/usr/local/bin/entr…"   13 days ago         Up 13 days          0.0.0.0:1801->8000/tcp, 0.0.0.0:1901->8081/tcp   drand_drand_1_1
```

Take note of the `NAME` of your container (last field). You need to use this name to issue commands to your drand node via `docker exec`.

To start a distributed key generation (DKG) process, you can run:

```bash
docker exec -d <NAME-OF-THE-DRAND-CONTAINER> drand share --connect "leader_addr:port" --tls-disable --nodes 5 --threshold 3 --secret "secret_string" --catchup-period 0
``` 

where `leader_addr:port` is the public address and port of the leader node (the one initiating the protocol), `nodes` is the number of participating drand nodes, `threshold ` is the BLS threshold, `secret` is a common secret shared among all of the participants and `catchup-period` defines how often run the catch-up with the other nodes (0 is the fastest).  
The common secret must be agreed upon before starting the DKG phase. To generate such a secret you can, for example use:

```bash
openssl rand -base64 32
```

Please note that one of the committee members must act as a leader (the only difference is that it will give the start to bootstrap this phase). As such, its command will be different:

```bash
docker exec -d <NAME-OF-THE-DRAND-CONTAINER> drand share --leader --tls-disable --nodes 5 --threshold 3 --secret "secret_string" --period 10s --catchup-period 0
``` 

where `period` defines the interval at which new randomness will be generated, in this case every 10 seconds. Always start first with the leader, and only after with the rest of the committee.

To check if the DKG phase was successful, you can query the drand daemon by either running:

```bash
docker exec -d <NAME-OF-THE-DRAND-CONTAINER> drand show chain-info
```

You can also use `curl -s localhost:1235/info | grep -Po '(?<="public_key":")[^"]*'`,  
`curl -s localhost:1235/info | jq -r .public_key` or just the `/info` API endpoint (e.g., `http://95.56.33.22:1235/info`). Note that the public API endpoints are linked to the `public-listen` port. You should get as response something like:

```
{"public_key":"884bc65f1d156d84e2bd2e794320dc29600290ca7c83fefb2455fbe2a07f2ae4f969f39de6b67b8005e3a328bb0196de",
"period":10,
"genesis_time":1597257090,
"hash":"62611117108ca7426908e019fbbb5dd85a25a5f8fff0f11a751bc1085945d91c",
"groupHash":"2cf2a305324d4fcc1b9b23132be3380b2a4b3711985dd46bd10f2183bbd4e6cb"} 
```

The `public_key` correspond to the distributed public key you will need to use on your GoShimmer node to configure the dRNG.

Since each committee member must share its GoShimmer node's public key, we recommend to set a static `autopeering.seed` in the `config.json` of GoShimmer. For instance:
```yaml
"autopeering": {
   "seed":"base58:9q491c3YWjbPwLmF2WD95YmCgh61j2kenCKHfGfByoWi"
}
```  
In this way, even if the db gets deleted, you will always reuse the same identity. 
You can then find your node's public key by querying the GoShimmer API `/info` endpoint. For more info on this, please refer to [Create a static GoShimmer identity](https://github.com/iotaledger/drng/wiki/Create-a-static-GoShimmer-identity)