##### Params
Pass argument as params to adapter  
```ruby
[:_values, [:_params, 'mrgl', true, 'rgl'], :z, [:f_1, :f_2, :f_3]]
['(VALUES($1, $2, $3) AS z (f_1, f_2, f_3))', ['mrgl', true, 'rgl']]
```

##### VALUES
Second and third arguments are nesessary right now, but in furure i'll do them optional.
Arguments:
- array of values, can be nested
- `AS` name
- column names  
```ruby
[:_values, [{u: [:name, :phone]}, :role, [:_params, 'rgl']], :z, [:n, :p, :r, :m]]
# => '(VALUES(u.name, u.phone, role, $1) AS z (n, p, r, m))'
```

##### COUNT
Arguments:
- column names  
TODO:
- true
- empty value  
```ruby
[:_count, :id] => 'COUNT(id)'
[:_count, :id, :name] => 'COUNT(id), COUNT(name)'
# TODO:
[:_count] => 'COUNT(*)'
```

##### NULLIF
Arguments:
- [columns](https://github.com/Aeonax/terrazine/wiki/Common-Patterns#columns)
- value - now it just interpolated in to string...=(

##### ARRAY
Arguments:
- `Hash` or `Constructor` interpolate as sub_query - `'ARRAY(#{build_sql argument.first})'`
- another values interpolate as [columns](https://github.com/Aeonax/terrazine/wiki/Common-Patterns#columns) => `'ARRAY[#{...}]'`

##### AVG
Arguments:
- [columns](https://github.com/Aeonax/terrazine/wiki/Common-Patterns#columns)

##### CASE
- `Array`s with 2 values
  - when
  - then
- last value `if != Array` - else value  
Everything just interpolate in to the string=(