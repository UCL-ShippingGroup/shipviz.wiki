To access an installation of CartoDB running in development mode (default environment from the instructions), some configuration files need changing:

Note: To know the IP of the server, do ```ifconfig``` and look for ethic and the IP will be right after ```inet addr:``` in the form _X.X.X.X_.

## At the server with IP _X.X.X.X_:

####```/etc/redis/redis.conf```
This file contains the configuration for Redis, which is in charge to serve Windshaft and CartoDB SQL API. 
By default, only connections from localhosts are allowed. Open the file for edit, look for this line:
 ```bind 127.0.0.1```
and replace with
```bind 0.0.0.0```

Optionally, to check this has gone fine, from a remote computer (_client_), install redis-cli (see http://redis.io/topics/quickstart), and try the following:
```redis-cli -h X.X.X.X ping```
This should return ```PONG```. In any other case, something's gone wrong. 

####```~/CartoDB-SQL-API/config/environments/development.js```
Look for the first appearance of a "host" variable and change it from ```'127.0.0.1'``` to ```''```. Otherwise it'll only accept connections from localhost!

####```~/Windshaft/config/environments/development.js```
Same as with CartoDB-SQL-API: Look for the first appearance of a "host" variable and change it from ```'127.0.0.1'``` to ```''```. Otherwise it'll only accept connections from localhost!

Once all these changes are gone, restart all the services. See [here](https://github.com/UCL-ShippingGroup/shipviz/wiki/CartoDBRestart).
