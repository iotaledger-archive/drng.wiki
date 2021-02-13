### Manual installation
Drand can be installed via [Golang](https://golang.org/). 
By default, drand saves the configuration
files such as the long-term key pair, the group file, and the collective public
key in the directory `$HOME/.drand/`.

#### Via Golang
Make sure that you have a working [Golang
installation](https://golang.org/doc/install) and that your
[GOPATH](https://golang.org/doc/code.html#GOPATH) is set.

Then compile drand via:
```bash
git clone https://github.com/iotaledger/drng
cd drng
go build
```

### Long-Term Key
To generate the long-term key pair `drand_id.{secret,public}` of the drand
daemon, execute
```
drand generate-keypair <address:port>
```
where `<address:port>` is the address from which your drand daemon is reachable. The
address must be reachable over a TLS connection directly or via a reverse proxy
setup. In case you need non-secured channel, you can pass the `--tls-disable`
flag.

For example, by running:
```bash
drand generate-keypair --tls-disable 172.16.222.3:8000
```

You should get something like:
```toml
[[Nodes]]
Address = "172.16.222.3:8000"
Key = "b03293e70589d34341ab9f141e7a57b43441083823fd4fab13d1900047c00c0337d6c51248bd33ab0f844143b469509a"
TLS = false
```

### Starting drand daemon
The daemon does not go automatically in background, so you must run it with ` &
` in your terminal, within a screen / tmux session, or with the `-d` option
enabled for the docker commands. Once the daemon is running, the way to issue
commands to the daemon is to use the control functionalities.  The control
client has to run on the same server as the drand daemon, so only drand
administrators can issue command to their drand daemons.
```bash
drand start --tls-disable --goshimmerAPIurl <http://address:port> --instanceID <uint32>
```
For example:
```bash
drand start --tls-disable --private-listen 0.0.0.0:8000 --public-listen 0.0.0.0:8081 --goshimmerAPIurl "http://172.16.222.5:8080" --instanceID 9999 --metrics 0.0.0.0:1236
```
Where `private-listen` and `public-listen` define the private and public API endpoints respectively.
`instanceID`: must be set to the dRNG instanceID of the specific committee. Reserved values are *1* and *1339* used for the official Pollen and X-Team community-based committee respectively. If you wish to create your own committee, *it must be used a different value*.

*Note:* altough running drand without *TLS* makes the protocol insecure, we suggest doing so to lower the entry barrier for being able to run a drand server.

### Distributed Key Generation
After running all drand daemons, each operator needs to issue a command to
start the DKG protocol. One can do so using the control client with:
```
drand share --connect "leader_addr:port" --tls-disable --nodes 5 --threshold 3 --secret "secret_string"
```

One of the nodes has to function as the leader to initiate the DKG protocol (no
additional trust assumptions), he can do so with:
```
drand share --leader --nodes 5 --threshold 3 --secret "secret_string" --period 10s
```

Once running, the leader initiates the distributed key generation protocol to
compute the distributed public key (`dist_key.public`) and the private key
shares (`dist_key.private`) together with the other participants. 
Once the DKG has finished, the keys are stored as
`$HOME/.drand/groups/dist_key.{public,private}`.

The `secret_string` has to be at least 32bytes long and all the participants must use the same.

**Distributed Public Key**: More generally, for third party implementation of
randomness beacon verification, one only needs the distributed public key. If
you are an administrator of a drand node, you can use the control port as the
following:
```bash
drand show chain-info
```

Otherwise, you can also use  
`curl -s localhost:8081/info | grep -Po '(?<="public_key":")[^"]*'`,  
`curl -s localhost:8081/info | jq -r .public_key`  
or the exposed API: `/info`.