When creating a role, you can apply filters to ensure only someone with the appropriate characteristics will fill that role. This is accomplished by adding filters--one per line--after a #person header in a plot file.
```
#person NAMEOFROLE
    filter argument argument
    filter argument
    ...etc
```

# Built-in filters
The library comes with several built-in filters:

| filter | expected arguments | example |
| --- | --- | --- |
| tag | string | `tag calm` |
| no_tag | string | `no_tag edible` |

# Adding Filters
The set of available filters can be expanded. The first step is to implement a `Filter<PartyMember>`. The arguments to the filter will be passed to it via a string[] array. It must have a valid constructor that accepts a string[]--otherwise it won't work.

The second step is to register your new filter in the FilterRegistrar. Pass in the string by which the filter can be accessed in the plot file. For example, the following:
```
FilterRegistrar.addPartyFilter(typeof(myFilter), "my_filter");
```
will result in the following being valid:
```
#person NAMEOFROLE
    my_filter argument(s)
    filter argument
    ...etc
```