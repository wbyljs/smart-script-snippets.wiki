The `{{}}` syntax is used to dynamically insert the arguments of your snippet into a certain part of the body of your snippet.

# Example
```lua
{
    ...
    Args = {
        ["foo"] = { default = 1 },
    },
    Body = {
        "foo is {{foo}}",
    },
    ...
}
```

```lua
--@foo{foo=10}

-- Replacement:
foo is 10
```