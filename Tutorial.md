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
PlotPoint plot = plotPointFactory.generatePlotPoint(thesaurus, party);

//Print out the story text
Console.WriteLine(plot.text);
```

When you run the program, the console should read:
"The hero charges around the corner and comes face to face with a goblin. The goblin cackles and draws its sword!"

Let's break this down line by line.
```
CommandRegistrar.buildDefaultLanguage();
FilterRegistrar.buildDefaultLanguage();
```
The library has a set of built-in commands and filters used to direct the flow of the story. Here, we set up the default command and filter set for use later in the tutorial. The command and filter set can be added to or even completely replaced.

```
Thesaurus thesaurus = new Thesaurus();
```
The library can replace marked words with synonyms you define. You'll learn how to use this feature later in the tutorial--but for now, we need an empty thesaurus to make everything work.

```
PlotPointRegistrar.basePath = "<your directory>/";
```
The PlotPointRegistrar is responsible for keeping track of and fetching your plot points. Here, we tell it where your plot points are located.

```
Party party = new Party();
```
Party keeps track of the people in your story and the resources available to them. Right now, there aren't any people in your story--but we do need an empty party to keep the compiler happy.

```
PlotPointFactory plotPointFactory = PlotPointRegistrar.GetPlotPointFactory("my_first_plot_point");
```
Here, we ask the PlotPointRegistrar for your plot point. It will look for a file named "my_first_plot_point.txt" in PlotPointRegistrar.basePath. So, if your base path is "C:/users/Odysseus/documents/story/", PlotPointRegistrar will try to fetch the file "C:/users/Odysseus/documents/story/my_first_plot_point.txt". The PlotPointRegistrar will return a PlotPointFactory, which will be used in the next line:

```
PlotPoint plot = plotPoint.generatePlotPoint(thesaurus, party);
```
Here, we ask the PlotPointFactory to insert characters into the story, replace words with synonyms, find and replace variables, and run any scripts encountered. The PlotPointFactory will output a usable plot point.

```
Console.WriteLine(plot.text);
```

Finally, we print out the plot text.

# Adding characters to your story

"The hero" is generic and boring. We'd like to select a specific person to fill the hero's role.

To do so, we need to define a "#person" in our plot file, like so:
```
#person HERO
```

Additionally, we need to direct the library to insert the hero's name into the story:
```
#text
$HERO.NAME$ charges around the corner and comes face to face with a goblin. The goblin cackles and draws its sword!
```
Anything between dollar signs is read as a variable, and will be replaced by the library. In this case, the hero's name will be inserted into the text.

The file should now look like this:
```
#person HERO
#text
$HERO.NAME$ charges around the corner and comes face to face with a goblin. The goblin cackles and draws its sword!
```

We can't run the story quite yet--the library doesn't have any characters to draw from. We'll need to add some. Add the following lines after Party party = new Party();
```
PartyMember steve = new PartyMember("Steve", new Male());
party.members.Add(steve);
PartyMember susan = new PartyMember("Susan", new Female());
party.members.Add(susan);
```

We've added Steve and Susan to the party. The library can select either one of them to fill the role of HERO. When we define Steve and Susan, we also have to give them a PronounPackage, so that the library can figure out what pronouns to use when they interact with something. Male and Female are the two default pronoun packages included in the library.

For a bucketload of fun, you can try procedurally generating characters instead of defining them manually.

Running your program should now produce one of the following two pieces of text:
"Steve charges around the corner and comes face to face with a goblin. The goblin cackles and draws its sword!"
"Susan charges around the corner and comes face to face with a goblin. The goblin cackles and draws its sword!"

Your program file should now look like this:
```
//Set up the scripting language and ancillary functions 
CommandRegistrar.buildDefaultLanguage();
FilterRegistrar.buildDefaultLanguage();
Thesaurus thesaurus = new Thesaurus();

//Tell the library where to find your story files
PlotPointRegistrar.basePath = "<your directory>/";

//Set up the cast of characters in your story. We'll add more here later. :)
Party party = new Party();
PartyMember steve = new PartyMember("Steve", new Male());
party.members.Add(steve);
PartyMember susan = new PartyMember("Susan", new Female());
party.members.Add(susan);

//load your plot point
PlotPointFactory plotPointFactory = PlotPointRegistrar.GetPlotPointFactory("my_first_plot_point");

//generate the plot point from the loaded file
PlotPoint plot = plotPointFactory.generatePlotPoint(thesaurus, party);

//Print out the story text
Console.WriteLine(plot.text);
```

# Specifying and filtering by characteristics
The library has the power to select people by their traits. Let's add a counterpoint to the intrepid hero: the coward!
```
#person HERO
    no_tag coward
#person COWARD
    tag coward
#text
$HERO.NAME$ charges around the corner and comes face to face with a goblin. The goblin cackles and draws its sword! $COWARD.NAME$ runs away screaming.
```
Each PartyMember has a set of tags, representing whatever arbitrary characteristics are convenient to your story. These could be personality characteristics (cowardly, brave, smarmy, nice), physical characteristics (athletic, fat, extra_arms), knowledge sets (class_rogue, class_knight, occupation_librarian), or anything else that strikes your fancy. In this case, we apply a filter to ensure that our HERO and COWARD have certain attributes. In this case, we apply the filter "no_tag coward" to the hero. It wouldn't make sense for our intrepid hero to be a coward. In the meantime, our coward _should_ have the tag coward, so we apply the filter "tag coward" to the coward.

Of course, this means we need to have some cowards in our party. Add the following to the party definition:
```
PartyMember jim = new PartyMember("Jim", new Male());
jim.tags.Add("coward");
party.members.Add(jim);
PartyMember alice = new PartyMember("Alice", new Female());
alice.tags.Add("coward");
party.members.Add(alice);
```

Now, when we run the program, it will ensure that Steve or Susan will be the hero, while Jim or Alice will be the coward. It might output something like this:

"Steve charges around the corner and comes face to face with a goblin. The goblin cackles and draws its sword! Jim runs away screaming."

# Using pronouns

Let's make the coward wet his/her pants:
```
#text
$HERO.NAME$ charges around the corner and comes face to face with a goblin. The goblin cackles and draws its sword! $COWARD.NAME$ runs away screaming. $COWARD.SEX.HESHE$ wets $COWARD.SEX.HISHER$ pants.
```
We can access the relevant pronoun package using ROLE.SEX, and the correct pronoun can be generated using one of the following variables:
* HESHE
* HIMHER
* HISHERS
* HISHER
* HIMSELFHERSELF

Now, the program can generate one of the two following coward segments:
Jim runs away screaming. he wets his pants.
Alice runs away screaming. she wets her pants.

# Sending commands to the word replacer
Did you notice that in the coward segment, he/she should have been capitalized, but wasn't? Luckily, the language has a series of built-in commands. You can access these commands by using a backslash ('\\').

The following are all available commands:
* \t - insert a tab
* \n - insert a newline
* \\^ - capitalize the next character.

So, we can fix the grammatical faux-pas by tweaking the coward segment slightly:
```
#text
$HERO.NAME$ charges around the corner and comes face to face with a goblin. The goblin cackles and draws its sword! $COWARD.NAME$ runs away screaming. \^$COWARD.SEX.HESHE$ wets $COWARD.SEX.HISHER$ pants.
```
The program can now generate one of the two following coward segments:
"Jim runs away screaming. He wets his pants.""
"Alice runs away screaming. She wets her pants."

The plot point file should now look like this:

```
#person HERO
    no_tag coward
#person COWARD
    tag coward
#text
$HERO.NAME$ charges around the corner and comes face to face with a goblin. The goblin cackles and draws its sword! $COWARD.NAME$ runs away screaming. \^$COWARD.SEX.HESHE$ wets $COWARD.SEX.HISHER$ pants.
```

# Giving the player options

The library comes with the ability to give the player options and branch the story.