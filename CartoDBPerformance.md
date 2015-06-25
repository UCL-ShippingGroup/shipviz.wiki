Some test files with a different number of rows can be found [here]().

I'm testing several ingestions and these are the results so far:

File | # Points | # Vessels | Ingestion time | Vis Quality | CartoDB dataset size | Comments 
--- | --- | --- |--- | --- | --- |--- 
[vessels100K.csv](https://github.com/UCL-ShippingGroup/shipviz/blob/master/cartoDB/utils/sample_data/vessels100k.csv) | 100K | ? | 1m | Very Good | ? | |


Note: Configuration on max rows, max file size, max concurrent ingestiongs, etc can be changed with:

```
 rake cartodb:set_custom_limits_for_user[development,157286400000,10000000,10] 
```

No need to restart server or anything.