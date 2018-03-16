# Format 
Format is Yaml.

exchange_common.yaml
```
name: Poloniex
handler: PoloniexExchange
---
name: Bittrex
handler: BittrexExchange
```

## References
Will be dereferenced used mongo query for referece object:
```
currency: {'name': 'BTC'}
```


= Objects
* exchange
* pool
* exchange_account
* pool_account
* currency
* configuration_group

# Where
data files contains in 'data' directory of the server.
1. Load <object>_common.yaml (if exists)
2. Load platform specific Shall be either '<object>_test.yaml', '<object>_development.yaml', '<object>_production.yaml'
3. Load installation specific <object>.yaml (is exists).

# Import
1. Lookup existing by primary key. 
2. If exists then update values, otherwise create new object.