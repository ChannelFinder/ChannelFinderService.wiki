# Installing natively on a Debian 10 host

## Pre-requisite packages

```sh
sudo apt-get install openjdk-11-jdk maven git curl wget
```

## Elastic Search install

```sh
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.3.2.deb
sudo dpkg -i elasticsearch-6.3.2.deb
sudo systemctl start elasticsearch
```

## Checkout and build

```sh
git clone https://github.com/ChannelFinder/ChannelFinder-SpringBoot.git cf
cd cf
mvn clean install
# wait for 140MB of jars to download...
```

## Elastic Search preparation

./src/main/resources/mapping_definitions.sh

# Startup and test

```sh
mvn spring-boot:run
```

Now in parallel run:

```sh
$ curl http://localhost:8080/ChannelFinder
{
  "name" : "ChannelFinder Service",
  "version" : "4.0.0",
  "elastichttps://github.com/ChannelFinder/ChannelFinder-SpringBoot/wiki" : {
    "status" : "Connected",
    "clusterName" : "elasticsearch",
    "clusterUuid" : "sA2L_cpoRD-H46c_Mya2mA",
    "version" : "6.3.2"
  }
}
```