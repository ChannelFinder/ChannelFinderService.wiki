# Running in containers with podman

This page describes one recipe for running the channelfinder services as containers using [podman](https://github.com/containers/podman),
which could be adapted to docker without too much difficulty.
The recipe is tested with ChannelFinderService 4.0.0 with podman 3.0.1 hosted on Debian 11 circa May 2022.

```
apt-get install podman
```

## Networking

While the main ChannelFinderServices uses HTTP/TCP,
the recsync service uses UDP broadcast/unicast for to announce its existence to EPICS IOCs.

One way to achieve this is to attach the containers to a Linux software bridge interface (`br0`).
This requires "root" containers, and will appear as a second distinct (static) IP address.

```
cat <<EOF > /etc/cni/net.d/epics.conflist
{
   "cniVersion": "0.4.0",
   "name": "epics",
   "plugins": [
      {
        "type": "bridge",
        "bridge": "br0",
        "runtimeConfig": {"mac": "11:22:33:44:55:66"},
        "ipam": {
            "type": "static",
            "addresses": [
                {
                    "address": "10.0.2.100/24",
                    "gateway": "10.0.2.1"
                }
            ],
            "routes": [
                {"dst": "0.0.0.0/0"}
            ],
            "dns": {
                "nameservers" : ["10.0.2.3"]
            }
        }
      }
   ]
}
EOF
podman network inspect epics
```

cf. Documentation for the [`"bridge"`](https://www.cni.dev/plugins/current/main/bridge/) and
[`"static"`](https://www.cni.dev/plugins/current/ipam/static/) plugins.

NOTE: this configuration does not include any firewall.

TODO: the MAC address setting is [parsed](https://github.com/containernetworking/plugins/blob/6264f7bff9495bf4d71e017844ff467346bf1840/plugins/main/bridge/bridge.go#L64-L66), but seems to be ignored.  So DHCP can't give a stable IP address.

## Pod

We want to constituent services to be able to directly communicate with each other.
In the language of podman, this can be achieved by by placing them into a "pod"
(aka. a shared Linux network namespace).

```
podman pod create --net epics --name cf
```

## ElasticSearch

First we must select a location for the persistent elasticsearch database.
Let's use `/var/lib/elastic`.

The elastic daemon runs with UID 1000 (in its container).
Since 

```
install -d -o1000 -g1000 /var/lib/elastic
```

This guide gives only the bare minimum steps required.
See the elasticsearch [docker install guide](https://www.elastic.co/guide/en/elasticsearch/reference/7.5/docker.html)
for full details on configuring/optimizing a host.

```
podman create --name elastic \
 --net epics \
 --volume /var/lib/elastic:/usr/share/elasticsearch/data \
 --env "discovery.type=single-node" \
 docker.elastic.co/elasticsearch/elasticsearch:6.4.3
podman start elastic
```

Verification:

```
wget -O - http://10.0.2.100/
```

Should print information including the elasticsearch daemon version.

## ChannelFinderService

For the main channelfinder service, we first construct a container image.


```
mkdir ChannelFinderService
cd ChannelFinderService
wget https://github.com/ChannelFinder/ChannelFinderService/releases/download/service-cf-4.0.0/ChannelFinder-4.0.0.jar
jar xf ChannelFinder-4.0.0.jar application.properties cf.ldif
```

Now edit `application.properties` and if necessary `cf.ldif` as necessary.
eg. for standalone demo, ensure that the following are set.

```
security.require-ssl=true
ldap.enabled = false
embedded_ldap.enabled = true
demo_auth.enabled = false
spring.ldap.embedded.ldif=file:///usr/local/share/cf.ldif
```

Now write the Containerfile (aka. Dockerfile)

```
cat <<EOF > Containerfile
FROM docker.io/library/eclipse-temurin:11-jre
MAINTAINER mdavidsaver

ARG VERSION=4.0.0
ENV VERSION=\${VERSION}

COPY ChannelFinder-\${VERSION}.jar application.properties cf.ldif /usr/local/share/

EXPOSE 8080 8443

USER nobody:nogroup

CMD java -Xmx128m \
 -jar /usr/local/share/ChannelFinder-\${VERSION}.jar \
 --spring.config.location=classpath:,file:///usr/local/share/application.properties
EOF
```

And build an image

```
podman build --build-arg VERSION=4.0.0 -t cf:4.0.0 .
```