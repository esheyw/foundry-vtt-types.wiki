- `@remarks` are comments from the types project to its users
- `@privateRemarks` are comments for other types project contributers

***

- `export {}` at the top of file if no imports
- `declare global {` is the first block in the file
- Namespaces go directly below the class they are for
- Non-global/exported types and declarations go below the global block
- Wherever possible, align property/method declaration order with foundry source order

***

- Method names starting with underscore are always protected, whether marked `@private`, `@protected`, `@internal`, any combination thereof, or unmarked.
- JSDoc comments that are actual text get copied as-is, removing type data and adding hyphens as necessary
- Param descriptions always align hyphens
- Deprecations should be marked `@deprecated` and have an `@remarks "Foundry Deprecation Warning Text"`

***

