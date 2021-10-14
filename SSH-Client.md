will have pages that shows ssh configurations and commands

## Port forwarding works if remote ip and port is accessible from bastion
ssh -i {bastion-private-key-file} -L {localhostport}:{remoteip}:{remoteip-port} linux@{bastionip}

## port forwarding with jump host

ssh -o ProxyCommand="ssh -i {bastion-private-key-file} -L {localhostport}:{remoteip}:{remoteip-port} -W %h:%p linux@{bastionip}" -i {bastion-private-key-file} -L {localhostport}:{remoteip}:{remoteip-port} linux@{remoteip-port}