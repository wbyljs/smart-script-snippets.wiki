The `{{}}` syntax is used to dynamically insert the arguments of your snippet into a certain part of the body of your snippet.

# Example
```lua
{
    ...
    Args = {
        ["foo"] = { default = 1 },
    },
    Body = {
        "foo is {{foo}}", -- It has to be the same name as the argument name.
    },
    ...
}
```

```lua
--@foo{foo=10}

-- Replacement:
foo is 10
```