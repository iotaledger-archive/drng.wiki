Before starting, we recommend that you create and set a static identity for your GoShimmer node. To do that, you will need to generate a random 32byte autopeering seed. You can use `openssl` or the `rand-seed` tool we provide under the GoShimmer folder `tools/rand-seed`.
For example, by running:
* `openssl rand -base64 32`: generates a random 32 byte sequence encoded in base64. The output should look like: `gP0uRLhwBG2yJJmnLySX4S4R5G250Z3dbN9yBR6VSyY=`
* `go run main.go` under the GoShimmer folder `tools/rand-seed`: generates a random 32 byte sequence encoded in both base64 and base58. The output is written into the file `random-seed.txt` and should look like:
```
base64:nQW9MhNSLpIqBUiZe90XI320g680zxFoB1UIK09Acus=
base58:BZx5tDLymckUV5wiswXJtajgQrBEzTBBRR4uGfr1YNGS
```

You can now copy one of that strings (together with the encoding type prefix) and paste it into the GoShimmer `config.json` under the `autopeering` section:

```
"autopeering": {
    "entryNodes": [
      "2PV5487xMw5rasGBXXWeqSi4hLz7r19YBt8Y1TGAsQbj@ressims.iota.cafe:15626"
    ],
    "port": 14626,
    "seed":"base64:gP0uRLhwBG2yJJmnLySX4S4R5G250Z3dbN9yBR6VSyY="
  },
``` 

Or if you are using docker and prefer to set this with a command, you can define the same by changing the GoShimmer docker-compose.yml:
```yml
goshimmer:
    network_mode: host
    image: iotaledger/goshimmer
    build:
      context: ./
      dockerfile: Dockerfile
    container_name: iota_goshimmer
    restart: unless-stopped
    command: >
      --node.enablePlugins=prometheus
      --autopeering.seed="base64:gP0uRLhwBG2yJJmnLySX4S4R5G250Z3dbN9yBR6VSyY="
    # Mount volumes:
    # make sure to give read/write access to the folder ./mainnetdb (e.g., chmod -R 777 ./mainnetdb)
    # optionally, you can mount a config.json into the container
    volumes:
      - ./mainnetdb/:/tmp/mainnetdb/:rw
      - ./config.json:/config.json:ro
    # Expose ports:
    # gossip:       - "14666:14666/tcp"
    # autopeering:  - "14626:14626/udp"
    # webAPI:       - "8080:8080/tcp"
    # dashboard:    - "8081:8081/tcp"
    ports:
      - "14666:14666/tcp"
      - "14626:14626/udp"
      - "9311:9311/tcp" # prometheus exporter
      - "8080:8080/tcp" # webApi
      - "8081:8081/tcp" # dashboard
```

Once you have your GoShimmer node running, you can get its Public Key by using `curl -s localhost:8080/info | grep -Po '(?<="publicKey":")[^"]*'`.  
You can also use 
`curl -s localhost:8080/info | jq -r .publicKey` or the API endpoint `/info`. For instance:
```json
version	"v0.3.0"
networkVersion	7
synced	true
beacons	
   public_key	"Gm7W191NDnqyF7KJycZqK7V6ENLwqxTwoKQN4SmpkB24"
   msg_id	"3rPaxj2waSFELvPvP68SaPnCQcQFSQQqpcSdpXyT3H7Sp6X4SZuoFzw1oNebQ3pUhM5Pb8dmmZw7QcRyqfmVu6wZ"
   sent_time	1598429698692117800
   synced	true	
   public_key	"9DB3j9cWYSuEEtkvanrzqkzCQMdH1FGv3TawJdVbDxkd"
   msg_id	"35hwTuxefJGiXGAvnZD2MwQXpUKxczonFvKZ537AzPcuErEYARAGzy9EXxAbWmSvHfFqRELkqmdB9uPwFTzmjhyr"
   sent_time	1598429692989803000
   synced	true
identityID	"CRPFWYijV1T"
publicKey	"GUdTwLDb6t6vZ7X5XzEnjFNDEVPteU7tVQ9nzKLfPjdo"
solidMessageCount	1131903
totalMessageCount	1131903
enabledPlugins	
disabledPlugins	
```

The field we are interested here is `publicKey`, the one right after `identityID` (to not be confused with `public_key` in the `beacons` section). You will need to use your `publicKey` as part of the `drng` section of the GoShimmer node configuration (see [GoShimmer setup](https://github.com/iotaledger/drng/wiki/GoShimmer)).