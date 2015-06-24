###Requirements

```
sudo apt-get -y install git

```

###Installation

1. Download repo
 
 ``` 
cd
git clone --recursive https://github.com/CartoDB/cartodb.git
 ```

1. Install PPAs

 ```
sudo apt-get update
sudo apt-get install -y python-software-properties
sudo add-apt-repository -y ppa:cartodb/base
sudo add-apt-repository -y ppa:cartodb/gis
sudo add-apt-repository -y ppa:cartodb/mapnik
sudo add-apt-repository -y ppa:cartodb/nodejs
sudo add-apt-repository -y ppa:cartodb/redis
sudo add-apt-repository -y ppa:cartodb/postgresql-9.3
sudo apt-get update
```





