# Introduction and explination
BulletFlask is based on paths and types. Objects will be layed out according to their type. Object will appear in a place according to their path.
This allows for great flexibility since every object may contain every other object. This is also practical for adding more features...

# An explination of the endpoints

### ```GET /api/content/create<arguments>```
Needs:
* type
* location
* name

Returns:
* "OK", 200 (If succeeded)
* false, 906
* "Unknown Type", 400
* [potential error by permission system], 500

- - -

### ```GET /api/content/get<arguments>```
Needs:
* location
* (html)

example for HTML formatted contents: ```https://myserver.com/api/content/get?location=/5/2/5/&html```

Returns __either__:
* tuple of contents (may be an error)
* html snippet of contents (if ?html)
* json formatted contents (regular output)
