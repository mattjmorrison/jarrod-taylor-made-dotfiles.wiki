# Adding Vim Snippets

The dotfiles are already set up to allow adding your own snippets. Here is an example of adding a console log javascript snippet.

Inside the `custom-configs` directory create a `custom-snips` directory and a file named `python.snippets`

`~/dotfiles/custom-snips/python.snippets`

``` 
snippet fun "Create Dummy Python Function" b
def example():
    print("This is an example")
endsnippet 
```

Refer to the [Ultisnips](https://github.com/SirVer/ultisnips) documentation for snippet file syntax.