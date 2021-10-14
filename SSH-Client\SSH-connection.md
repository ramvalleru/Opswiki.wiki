ssh -i {bastion-private-key-file} -L {localhostport}:{remoteip}:{remoteip-port} linux@{bastionip}

## port forwarding with jump host

ssh -o ProxyCommand="ssh -i dt-ref-bastion.key -L 15672:80.158.21.190:15672 -W %h:%p linux@80.158.21.190" -i dt-ref-bastion.key -L 15672:10.24.5.21:15672 linux@10.24.5.21