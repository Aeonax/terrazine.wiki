## Description
Terrazine is not just parser of data structures in to SQL. It provides tools for sending query to db, parsing result and presenting it.

### Building SQL
SQL described by data structures. You can build data structures with the help of Constructor, that provides methods like `select`, `join`, `with` and so on. In future I would add helper methods for structures building.

##### [Data structures](https://github.com/Aeonax/terrazine/wiki/Data-Structures)
- [Common structures](https://github.com/Aeonax/terrazine/wiki/Common-Patterns)
- [With](https://github.com/Aeonax/terrazine/wiki/WITH)
- [Select](https://github.com/Aeonax/terrazine/wiki/SELECT)
- [From](https://github.com/Aeonax/terrazine/wiki/FROM)
- [Join](https://github.com/Aeonax/terrazine/wiki/JOIN)
- [Where](https://github.com/Aeonax/terrazine/wiki/Common-Patterns#conditions)
- [Order](https://github.com/Aeonax/terrazine/wiki/ORDER)  
- [Another clauses](https://github.com/Aeonax/terrazine/wiki/Data-Structures#not-mentioned-at-home-page)
##### [Constructor](https://github.com/Aeonax/terrazine/wiki/Constructor)
You can initialize constructor by `Terrazine.new_constructor(structure = {})`
Now it under development and have only several methods, some of them just rewrite structure without merging it.
- Select
- With
##### Helper methods
Just helpers for describing data structure... they are still at the stage of deliberation-_- Someone advise me to add more functions - they are easier than data structures?

### Sending query
You can send request by `Terrazine.send_request(structure, params = {})`. For now params used for parsing/representing result options and for specifying db connection.
- :connection - db connection instance
- :types - describing db result parsing structure. For example if you from db got `result.field => '{val_1, val_2}'` you should add `types: {field: :array}` to params
- :presenter_options

### Parsing Result
If db gem doesn't parse result as you wish you can specify `:types` option to the `sending_request` params. In future there should be possibility to define them in constructor.  