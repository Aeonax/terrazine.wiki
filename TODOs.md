## Architecture
- Relocate presenters/results and so on in separate namespace/namespaces...
- Inspect everything now and be terrified...

## Data Structures
- Insert
- Update - refactor

## Constructor
- Add options to constructor

## Result implementation
### Parsing
- Meditate over custom parser - lambda/method/class?

### Result
- Investigate how can i delegate `[]` method from result to rows
- Delegate `blank?` to the rows... And what else?
- rename `pg_result` to `result`.

### Presenter
- Presenter crashes if it facing not existing value in result.
- :delete keys option
- WTF!? `:types` doesn't support lambdas or objects and doesn't contain full list of PG type maps-_-

## Documentation
- Insert
- Update

## SQL Functions
- Meditate over it