The following are obvious areas for improvement:

* Make the sample project better. Ideally, it won't get too huge, and will have a well-defined, easy-to-find start point, but it could definitely be both bigger and better-written than it is now.
* Add branching within the scripting language. Contact me before you begin work; I want to make sure your plans will gel with mine.
* Add a wider range of default filters and commands.
* Improve the PlotContextFactory so that it doesn't generate the entire search space when building the plot context. That's really dumb. Find some other way to do it. (Every valid plot context should have an equal chance of being generated.)
* The PlotContextFactory currently tests the whole search space when determining if a plot context can be generated. That's really dumb. Fix it.
* Implement the #custom header that can tack any string onto any object for parsing + action by the user.
