- `export {}` at the top of file if no imports
- `declare global {` is the first block in the file
- namespaces go directly below the class they are for
- non-global/exported types and declarations go below the global block


***


- method names starting with underscore are always protected, whether marked `@private`, `@protected`, `@internal`, any combination thereof, or unmarked.
- param descriptions always align hyphens