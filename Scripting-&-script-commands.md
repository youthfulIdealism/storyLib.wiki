The library contains a series of scripting commands. These can be found either inside a script, or inside an [option](https://github.com/youthfulIdealism/storyLib/wiki/Options). A script begins either the line after a #script header, or the line after an #option header, and ends when the next header begins.

The following scripting commands are built in by default:

| command | arguments | example | function |
| --- | --- | --- | --- |
| kill | role | `kill VICTIM` | adds the tag "DEAD" to the party member filling the role |
| continue_story | path to story relative to PlotPointRegistrar's base path | `continue_story deeper_into_the_woods` | variable; implemented on the user's end. Intended to continue the story with all roles maintained from the last plot point. |
| change_story | path to story relative to PlotPointRegistrar's base path | `change_story onto_the_dunes` | variable; implemented on the user's end. Intended to wipe the roles and continue the story. |
| resource_add | Resource name, amount | `resource_add WATER 50` | adds amount of resource to the party's resource stockpile |
| resource_subtract | Resource name, amount | `resource_add MEAT 50` | subtracts amount of resource from the party's resource stockpile |
| resource_set | Resource name, amount | `resource_add MORALE 50` | sets the resource to amount |
| add_tag | Role, string | `add_tag SNOB defenestrated` | adds a tag to the person filling the Role |
| remove_tag | Role, string | `remove_tag SHOPKEEPER broke` | removes a tag from the person filling the Role  |

# Adding scripting commands
First, you need to find or implement the correct argument finder for your command. The argument finder will take an array of string arguments and convert them to whatever form needed by your command. For examples, take a look at the existing argument finders.

Next, implement the command. Again, the existing commands are good examples.

Last, register your new command with the CommandRegistrar. For example, the following registry:
```
CommandRegistrar.addCommand(new MyCommand(), "my_command");
```

would render the following valid syntax:
```
#script
    my_command arg arg etc
```