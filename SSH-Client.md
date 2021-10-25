will have pages that shows ssh configurations and commands

## Port forwarding works if remote ip and port is accessible from bastion
ssh -i {bastion-private-key-file} -L {localhostport}:{remoteip}:{remoteip-port} linux@{bastionip}

## port forwarding with jump host

ssh -o ProxyCommand="ssh -i {bastion-private-key-file} -L {localhostport}:localhost:{remoteip-port} -W %h:%p linux@{bastionip}" -i {bastion-private-key-file} -L {localhostport}:localhost:{remoteip-port} linux@{remoteip-port}

## Solution: Depreciated ssa-rsa algorithm after OpenSSH 8.1 client

https://confluence.atlassian.com/bitbucketserverkb/ssh-rsa-key-rejected-with-message-no-mutual-signature-algorithm-1026057701.html

ssh -vvvv {user}@ip -i private.key -o HostKeyAlgorithms=+ssh-dss -o PubkeyAcceptedKeyTypes=+ssh-rsa