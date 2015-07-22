By default, the limit of rows in CartoDB is 500000. To  set custom platform limits for a user you can use the set_custom_limits_for_user rake task : 

```
rake cartodb:set_custom_limits_for_user[username,import_file_size,table_row_count,concurrent_imports] 
```

For the user "development" in my local CartoDB install, I've used the following:
```
rake cartodb:set_custom_limits_for_user[development,157286400000,10000000,10] 
```

See [this script for more config options](https://github.com/CartoDB/cartodb/blob/master/script/create_dev_user).

Also executing ```rake -D``` from $HOME/cartodb, we can see the list of all rake tasks and a description of what they do.
