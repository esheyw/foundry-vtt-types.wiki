- `@remarks` are comments from the types project to its users
- `@privateRemarks` are comments for other types project contributers

***

- `export {}` at the top of file if no imports
- `declare global {` is the first block in the file
- Namespaces go directly below the class they are for
- Non-global/exported types and declarations go below the global block
- Wherever possible, align property/method declaration order with foundry source order

***

- Method names starting with underscore are *often* protected, but not always, based on several factors, see <https://discord.com/channels/732325252788387980/793933527065690184/1306872850942132335>
- guidelines for using `void` in a return type union: <https://discord.com/channels/732325252788387980/793933527065690184/1307837213966598277>
- JSDoc comments that are actual text get copied as-is, removing type data and adding hyphens as necessary
- Param descriptions always align hyphens
- Deprecations should be marked `@deprecated` and have an `@remarks "Foundry Deprecation Warning Text"`

***

