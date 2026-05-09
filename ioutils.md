The small `ioutils.fn` file provides some basic functions for working with file handles

| Name | Signature | Description |
|------|-----------|-------------|
| `with_output_to` | `string -> (file -> #t) -> maybe(#t)` | If the file can be opened, calls the handler and returns `some(#t)` |
| `with_input_from` | `string -> (file -> #t) -> maybe(#t)` | If the file can be opened, calls the handler and returns `some(#t)` |
| `with_buffer` | `(file -> #t) -> maybe(#t)` | Opens a buffer and passes it to the handler, returning a `maybe` of the result. |
| `to_string` | `#t -> string` | Uses `with_buffer` to write the `#t` to a buffer then read back the result (which is why it's in ioutils) |

`ioutils.fn` also exports a useful little operator: `$` is prefix `to_string`.

Next: [Built-Ins](Builtins)