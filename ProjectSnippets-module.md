The `ProjectSnippets` module in a ModuleScript that uses the plugin to find the Snippets in your current project. This module returns a table with snippets

## Snippet Structure
NOTE: A snippet is a TABLE.

- `Name`: Name of the snippet   `[string]`
- `Description`: Description of the snippet (will be shown in the autocompletion tab) `[string]`
- `Body`: Code of your snippet   `[table<string>]`
- `Args`: Arguments of your snippet   `[dict]`
  - `Default`: Default value of the argument `[any]`

```lua
	{
		Name = "Foo",
		Body = {

		},
		Description = "Foo",
		Args = {
			["foo"] = {
				Default = "foo",
			},
		},
	},
```