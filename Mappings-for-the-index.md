
To update the mapping for the new index.
```
curl -X PUT "http://localhost:9200/sample-index-appeal-pim-data" -H 'Content-Type: application/json' -d @mappings.json

curl -X PUT "http://localhost:9200/item_documents" -H 'Content-Type: application/json' -d @mappings.json
```