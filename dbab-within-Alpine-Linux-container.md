
## What is dbab-alpine

A _turn key_ solution as a central LAN server, wrapped in a small docker container. 

- Provides DNS, DHCP, [ads filtering](https://github.com/suntong/dbab#advantages), and optionally [local caching](https://en.wikipedia.org/wiki/Squid) services for machines on the LAN
- All configuration for all aforementioned services are done almost automatic
- Only less than 50M in image size (49.2MB as we speak)
- Compressed size is only less than 20MB if uploaded to docker hub (17.36 MB as we speak)

## Test it using gitpod

### Open this project in gitpod workspace

- Register a free account on gitpod if you haven't already
- Open this project on gitpod by visiting the url of  
  https://gitpod.io/#https://github.com/suntong/dbab-packer

### Add necessary tools to gitpod workspace

In terminal,

```sh
sudo apt update
sudo apt install -y packer bind9-dnsutils
packer version

curl -JLO https://github.com/goreleaser/nfpm/releases/download/v2.30.1/nfpm_2.30.1_amd64.deb
sudo apt install -y ./nfpm_2.30.1_amd64.deb
nfpm -v
```

### Provide 2nd IP

`sudo ip a add 10.0.5.5/30 dev eth0`


### Build-alpine base docker container

```sh
cd build-alpine
docker build -t sys/dbab-alpine:base .
```

### Build dbab alpine apk with nfpm

```sh
cd /workspace

git clone https://github.com/suntong/dbab.git
cd /workspace/dbab

# optionally
git checkout IPv6

nfpm -v
nfpm pkg -f .github/dbab.yaml -p apk
```

### Build-alpine work docker container

```sh
cd /workspace/dbab-packer/build-alpine

domainname=googleusercontent.com
server_ip_r=`hostname -I | awk '{print $1}'`
server_ip_v=`hostname -I | awk '{print $2}'`
server_ip_6=`ip -6 addr show scope link | sed -n '/^.*inet6 /{s///; s/\/64 scope .*$//; p; q; }'`
server_ip_6='::1'

docker rm dbab-alpine -f
packer build -on-error=ask -var server_domain=$domainname -var server_hostname_v=tyrian -var server_hostname_r=$HOSTNAME -var server_ip_r=$server_ip_r -var server_ip_v=$server_ip_v -var server_ip_6=$server_ip_6 dbab-docker.json
```

### Run the alpine work docker container

```sh
docker run -d --net=host --cap-add=NET_ADMIN --volume=/var/lib/misc:/var/lib/misc --name dbab-alpine --hostname dbab-alpine --restart=always sys/dbab-alpine:latest
docker exec -it dbab-alpine /bin/sh -c 'ls -l /var/lib/misc /etc/dnsmasq.d/; head /etc/dbab/dbab.*'
```

### Check

```sh
echo $server_ip_v

dig @$server_ip_v +short 101com.com doubleclick.net ads.yahoo.com s0.2mdn.net example.com
10.0.5.5
10.0.5.5
10.0.5.5
10.0.5.5
93.184.216.34
```

### Change nameserver

```sh
echo $server_ip_v
echo nameserver $server_ip_v | sudo tee /etc/resolv.conf

host 101order.com

```

### Verify dbab pixel server

```sh
curl -s --head $server_ip_v/any/path/abc.png
curl -s --head s0.2mdn.net
curl -v6 -s --head s0.2mdn.net
```

## Old method (for reference)

### How to build

Having

- [setup a static IP and a second IP](https://github.com/suntong/dbab/wiki/Dbab-From-Start-To-Finish#static-ip) (theoretically single IP and docker using host networking could also work, but for max protection, separated IP is better), and
- [disabled router's DHCP and DNS services](https://github.com/suntong/dbab-packer#synopsis) (may also do afterwards)

then run

```sh
docker build -t sys/dbab-alpine:base .

packer build -on-error=ask -var server_domain=mine.org -var server_hostname=my-dmz -var server_ip=192.168.0.100 -var target_name=sys/dbab-alpine dbab-docker.json
```

on a host with `mine.org` as domain name, and `192.168.0.100` as the second IP, whose host-name will be assigned as `my-dmz`. It will build into a docker image called `sys/dbab-alpine:latest`.

The latest `dbab.apk`, which is required for above build, can be downloaded from dbab release page, like [dbab_1.5.0-1_all.apk](https://github.com/suntong/dbab/releases/download/1.5.01/dbab_1.5.0-1_all.apk).

### How to run

    docker run -d --restart=always --net=host --cap-add=NET_ADMIN --name dbab-docker --hostname my-dmz sys/dbab-alpine:latest

after having disabled ***host*** machine's local DNS resolution service. E.g.,

`sudo systemctl stop systemd-resolved.service`


