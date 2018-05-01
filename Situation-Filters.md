Situational filters ensure that actions only take place if certain situational characteristics are met. Situational filters work like this:

```
#filter
    condition argument argument
    condition argument
    condition
    ...etc
    #heading blah blah blah
    #heading blah blah blah
#end

```

Everything between the #filter and #end tag is added to the plot only if all the conditions can be met AND all roles declared between the #filter and #end tag can be filled successfully.

The library comes with a number of built-in situational filters:

| filter | arguments | example |
| --- | --- | --- |
| person_is_declared | role | `person_is_declared SHOPKEEPER` |
| person_is_not_declared | role | `person_is_declared VICTIM` |
| has_resource | resource, amount | `has_resource WATER 10` |
| not_enough_resource | resource, amount | `not_enough_resource FOOD 10` |

Filters can be nested inside each other. Any scripts inside the filter will be run only if the filter conditions are met and all roles inside the filter have been fulfilled.

# Adding Situational Filters

The set of available filters can be expanded. The first step is to implement a `Filter<PlotContext>`. The arguments to the filter will be passed to it via a string[] array. It must have a valid constructor that accepts a string[]--otherwise it won't work.

The second step is to register your new filter in the FilterRegistrar. Pass in the string by which the filter can be accessed in the plot file. For example, the following:

FilterRegistrar.addContextFilter(typeof(myFilter), "my_filter");
will result in the following being valid:

```
#filter
    my_filter argument argument
    #text
    My filter fired
    #etc....
#end

```