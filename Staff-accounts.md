By default, staff accounts are stored in `dat/accounts.txt` (assuming `STORAGE_PATH` is also set to the default `dat/`).<br />
If you're using multiple boards on your site, config.php files of the boards can all reference to the same `accounts.txt` file. To do this, set `ACCOUNT_FLATFILE` to the full path of the shared `accounts.txt` file.

The accounts.txt file follows this structure:<br />
ID<>USERNAME<>HASH<>ACCESSLEVEL

For example:
```
0<>Adminusername<>wojoowjtouuieriueiwjroiweiew<>4
1<>Modusername<>fwbwrrjoiwjroiwjeoirewjoijoehjwe<>3
2<>Janitorusername<>nfkwejroiewjreroiewoiewjrjnwkj<>2
```

To generate hashes, use `Utilities/genhash.php`