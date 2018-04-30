# Building your first plot point

StoryLib uses it's own scripting and word-replacement language. This language uses sections marked with the # symbol to tell the library what to do.

We'll start by writing and displaying a plot point via the command line.

Plot point saved in <your directory>/my_first_plot_point.txt:
```
#text
The hero charges around the corner and comes face to face with a goblin. The goblin cackles and draws its sword!
```

"#text" tells the library that everything between "#text" and the next section marker is text that should get displayed to the user.

We have a plot point file, but now we need to load, interpret, and display the file.

The following all goes inside your C# program's "main" function:
```
//Set up the scripting language and ancillary functions 
CommandRegistrar.buildDefaultLanguage();
FilterRegistrar.buildDefaultLanguage();
Thesaurus thesaurus = new Thesaurus();

//Tell the library where to find your story files
PlotPointRegistrar.basePath = "<your directory>/";

//Set up the cast of characters in your story. We'll add more here later. :)
Party party = new Party();

//load your plot point
PlotPointFactory plotPointFactory = PlotPointRegistrar.GetPlotPointFactory("my_first_plot_point");

//generate the plot point from the loaded file
PlotPoint plot = plotPoint.generatePlotPoint(thesaurus, party);

//Print out the story text
Console.WriteLine(plot.text);
```