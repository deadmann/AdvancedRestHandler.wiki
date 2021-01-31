This page provides samples and info about how to get started with ARH.

To make your first request you will need to create an instance of `AdvancedRestHandler` class, or it's wrappers.

The classes that currently can be used are:

- `AdvancedRestHandler`: Uses `PascalCase` name handling while processing `JSON` data, e.g.: `HelloWorld`
- `ArhCamelCaseWrapper`: Uses `CamelCase` name handling while processing `JSON` data, e.g.: `helloWorld`
- `ArhSnakeCaseWrapper`: Uses `SnakeCase` name handling while processing `JSON` data, e.g.: `hello_world`

