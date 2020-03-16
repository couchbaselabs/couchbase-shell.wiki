Recipes should on the one hand give you quick one-liners you can modify and apply, but on the other hand show you what's possible and spark some inspiration. Note that since the shell is evolving quickly, some of the lines might be outdated.

# Loading Documents
Documents can be loaded through various services, from kv to n1ql etc.

## Load Documents via KV from a CSV file
If you have a csv like the following (important is the `id` column):

```csv
id,flown,count
airline_10,true,3
airline_10765,false,0
``` 

The ID column will be automatically used and the documents loaded:

```
open input.csv | kv-get
```

If the ID column has a different name, you can either rename it via nushell or use the `--id-column` flag on the `kv-get command`.

# Fake Data
The shell ships the `fake` utility which you can use to either just return fake data or store it into couchbase directly.

## Store Fake Data in a JSON file

```
fake --template examples/fake-templates/user.tera --num-rows 5 | save users.json
```