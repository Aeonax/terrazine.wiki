You can create Constructor instance by calling `Terrazine.new_constructor`. It optional accepts data structure.  
```ruby
constructor = Terrazine.new_constructor
constructor_2 = Terrazine.new_constructor select: [field_1, field_2], from: :table
```  
#### Instance methods
Instance methods write or combine data inside constructor instance.
Not finished methods - just rewrites structure without combination with existing data.  
- [ ] with
- [x] select/distinct_select
- [ ] from
- [ ] join
- [x] where
- [x] limit
- [x] paginate
- [x] merge - just merging instance structure with argument
- [x] build_sql