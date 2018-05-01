Options allow for player agency and branching story paths. Each option is packaged with a name (ex: "Throw acid on the wizard", "Pull the sword from the stone") and a script defining what happens when the option is selected. Valid syntax goes like this:
```
#option Blah blah blah blah
    script_command argument argument
    script_command
    script_command argument
    ...etc
```