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

We've added Steve and Susan to the party. The library can select either one of them to fill the role of HERO. When we define Steve and Susan, we also have to give them a [PronounPackage](https://github.com/youthfulIdealism/storyLib/wiki/Pronoun-Packages), so that the library can figure out what pronouns to use when they interact with something. Male and Female are the two default pronoun packages included in the library.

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
Each PartyMember has a set of [tags](https://github.com/youthfulIdealism/storyLib/wiki/Tags), representing whatever arbitrary characteristics are convenient to your story. These could be personality characteristics (cowardly, brave, smarmy, nice), physical characteristics (athletic, fat, extra_arms), knowledge sets (class_rogue, class_knight, occupation_librarian), or anything else that strikes your fancy. In this case, we apply a [filter](https://github.com/youthfulIdealism/storyLib/wiki/PartyMember-Filters) to ensure that our HERO and COWARD have certain attributes. In this case, we apply the filter "no_tag coward" to the hero. It wouldn't make sense for our intrepid hero to be a coward. In the meantime, our coward _should_ have the tag coward, so we apply the filter "tag coward" to the coward.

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

The library comes with the ability to give the player options and branch the story. In order to do this, we need to make some pretty big changes to the C# file. Here's the whole class:

```
class Program
    {
        public static Program instance;
        public PlotPoint plot;
        public Thesaurus thesaurus;
        public Party party;

        static void Main(string[] args)
        {
            instance = new Program();
            instance.setUp();
            instance.printTextAndPresentOption();
        }

        public void setUp()
        {
            //Set up the scripting language and ancillary functions 
            CommandRegistrar.buildDefaultLanguage();
            FilterRegistrar.buildDefaultLanguage();
            thesaurus = new Thesaurus();

            //Tell the library where to find your story files
            PlotPointRegistrar.basePath = "<your path>/";

            //Set up the cast of characters in your story. We'll add more here later. :)
            party = new Party();
            PartyMember steve = new PartyMember("Steve", new Male());
            party.members.Add(steve);
            PartyMember susan = new PartyMember("Susan", new Female());
            party.members.Add(susan);
            PartyMember jim = new PartyMember("Jim", new Male());
            jim.tags.Add("coward");
            party.members.Add(jim);
            PartyMember alice = new PartyMember("Alice", new Female());
            alice.tags.Add("coward");
            party.members.Add(alice);

            //load your plot point
            PlotPointFactory plotPointFactory = PlotPointRegistrar.GetPlotPointFactory("my_first_plot_point");

            //generate the plot point from the loaded file
            plot = plotPointFactory.generatePlotPoint(thesaurus, party);

            //Add handlers for the story continuing.
            PlotPoint.continuePlotArcEvent += continueStoryEvent;
            PlotPoint.newPlotArcEvent += changeStoryEvent;
        }


        public void printTextAndPresentOption()
        {
            //Print out the story
            Console.WriteLine(plot.text);

            //print out each option available to the player
            for (int i = 0; i < plot.options.Count; i++)
            {
                Console.WriteLine("\t" + i + "] " + plot.options[i].descriptor);
            }

            //get the player choice
            string choiceStr = Console.ReadLine();
            int choice = -1;
            while (!int.TryParse(choiceStr, out choice))
            {
                choiceStr = Console.ReadLine();
            }

            //tell the plot to do whatever the player asked
            plot.MakeChoice(choice);

            //print out the results of the choice.
            printTextAndPresentOption();
        }

        static void continueStoryEvent(object sender, Command_Contnue_Story_Args e)
        {
            //Switch to the next plot. Roles are maintained.
            instance.plot = e.nextPlotPoint.generatePlotPoint(instance.plot.context, instance.thesaurus);
        }

        static void changeStoryEvent(object sender, Command_Contnue_Story_Args e)
        {
            //Switch to the next plot. Roles are re-generated.
            instance.plot = e.nextPlotPoint.generatePlotPoint(instance.thesaurus, instance.party);
        }
    }
```

Most of the setup stayed the same. The new piece is this:
```
PlotPoint.continuePlotArcEvent += continueStoryEvent;
PlotPoint.newPlotArcEvent += changeStoryEvent;
```
Whenever the plot moves forward, it fires either a continueStoryEvent or a changeStoryEvent. Since we want to react to the plot moving foward, we need to capture those events...

...which brings us to our event-capturing functions:

```
static void continueStoryEvent(object sender, Command_Contnue_Story_Args e)
{
    //Switch to the next plot. Roles are maintained.
    instance.plot = e.nextPlotPoint.generatePlotPoint(instance.plot.context, instance.thesaurus);
}

static void changeStoryEvent(object sender, Command_Contnue_Story_Args e)
{
    //Switch to the next plot. Roles are re-generated.
    instance.plot = e.nextPlotPoint.generatePlotPoint(instance.thesaurus, instance.party);
}
```

Each one of these finds out what the next plot point is and assigns it to instance.plot so that it can be printed.

What's the difference between these two functions?

The continueStoryEvent fires when the script wants to continue the story with the same characters assigned to each role. 

The changeStoryEvent fires when the script wants to start a plot point and reroll which characters are assigned to each role.

```
public void printTextAndPresentOption()
        {
            //Print out the story
            Console.WriteLine(plot.text);

            //print out each option available to the player
            for (int i = 0; i < plot.options.Count; i++)
            {
                Console.WriteLine("\t" + i + "] " + plot.options[i].descriptor);
            }

            //get the player choice
            string choiceStr = Console.ReadLine();
            int choice = -1;
            while (!int.TryParse(choiceStr, out choice))
            {
                choiceStr = Console.ReadLine();
            }

            //tell the plot to do whatever the player asked
            plot.MakeChoice(choice);

            //print out the results of the choice.
            printTextAndPresentOption();
        }
```
This is almost exactly the same as before, but now, we can present and make choices.

Now we can change the plot file to add branching stories:

```
#person HERO
    no_tag coward
#person COWARD
    tag coward
#text
$HERO.NAME$ charges around the corner and comes face to face with a goblin. The goblin cackles and draws its sword! $COWARD.NAME$ runs away screaming. \^$COWARD.SEX.HESHE$ wets $COWARD.SEX.HISHER$ pants.

#option Stab the goblin
	continue_story stab_goblin
#option Give the goblin pie
	continue_story give_goblin_pie
```
The #option header works like this: everything on the same line as "#option" is the option text. Each line between the "#option" header and the next header can contain a scripting command. "continue_story" is one of the default scripting commands that tells the library to look for the next story segment. Use "continue_story" when you want to preserve roles--the person assigned to HERO will still be HERO in the next story segment. Use "change_story" when you want the library to assign new people to all roles.

Of course, now we need a story where the hero stabs the goblin, and a story where the hero gives the goblin pie.

Add a new text file named "stab_goblin" to the folder your starting story is in. Paste the following into it:
```
#text
$HERO.NAME$ stabs the goblin in the face. What fun!

#option continue
	change_story my_first_plot_point
```

Add a new text file named "give_goblin_pie" to the folder your starting story is in. Paste the following into it:
```
#text
$HERO.NAME$ gives the goblin a pie. They're now best friends!

#option continue
	change_story my_first_plot_point
```

Now when you run the story, you should have the option to make the hero stab the goblin or give the goblin pie. Continuing the story after the choice brings you back to the first plot point--but because "change_story" was used instead of "continue_story", the roles are wiped and reassigned.

# Resources and More Scripting

The Party can have resources. Resources are primarily modified through scripting. Let's give the player a new resource; health. When health drops low enough, we'll give the player the option to drink a health potion.

Add the following line to setUp(), right after you add the characters to the party:

```
//set up resources
party.resources.Add("HEALTH", 100);
```

This way, the player starts with 100 health. It's generally useful for a player to know what resources are available to them, so we'll add a line to the plot file to show the player their current health:
```
#person HERO
    no_tag coward
#person COWARD
    tag coward
#text
$HERO.NAME$ charges around the corner and comes face to face with a goblin. The goblin cackles and draws its sword! $COWARD.NAME$ runs away screaming. \^$COWARD.SEX.HESHE$ wets $COWARD.SEX.HISHER$ pants.

You have $RESOURCE.HEALTH$ health.

#option Stab the goblin
	continue_story stab_goblin
#option Give the goblin pie
	continue_story give_goblin_pie
```

The player's current health should now be displayed whenever this plot point is encountered. You can show any resources by using
```
$RESOURCE.<resource name>$
```

Now, we should subtract player health when stabbing the goblin. Goblins don't let themselves get stabbed without putting up a fight.

There are two ways to do this: you can add a script line to the option, or you can add a script to the stab_goblin plot point. We'll try both ways. Here's how you add a script line to the option:
```
#person HERO
    no_tag coward
#person COWARD
    tag coward
#text
$HERO.NAME$ charges around the corner and comes face to face with a goblin. The goblin cackles and draws its sword! $COWARD.NAME$ runs away screaming. \^$COWARD.SEX.HESHE$ wets $COWARD.SEX.HISHER$ pants.

You have $RESOURCE.HEALTH$ health.

#option Stab the goblin
        resource_subtract HEALTH 30
	continue_story stab_goblin
#option Give the goblin pie
	continue_story give_goblin_pie
```

The script will be executed when the player selects the option, before the next script is displayed.

This can also be accomplished by modifying the stab_goblin plot file:
```
#text
$HERO.NAME$ stabs the goblin in the face. What fun!
#script
	resource_subtract HEALTH 30

#option continue
	change_story my_first_plot_point
```

The script will be run before the plot point is generated.

# Filtering

You can make anything dependent on conditions. Want an option to be available only when you have enough resources? You can do that. Want to add text if someone in the party has the tag "grouchy_pants"? Doable.

These sorts of things are accomplished with the "#filter" header. Everything between a "#filter" header and "#end" header are added to the plot point IF:
* all the filter conditions are met AND
* all the roles declared in the filter can be filled

For example, we'll give the player the option to drink a health potion when his/her health is too low. First, we'll add a plot point for the health potion, named "drink_health_potion":
```
#text
$HERO.NAME$ ducks around the corner and glugs a health potion.

#script
	resource_set HEALTH 100

#option continue
	change_story my_first_plot_point
```

Now, we have to add a filter with the option to my_first_plot_point:
```
#filter
	not_enough_resource HEALTH 20
	#option Drink a health potion
		continue_story drink_health_potion
#end
```

You should now have an option to drink a health potion whenever your health goes below 20.

Options aren't the only thing that can be added in a #filter. You can add text (which will always be appended at the end), roles, scripts, or even nested #filters.

# Using the Thesaurus
The library has the ability to dynamically replace common words with words drawn by from a user-defined thesaurus. We'll try replacing the word "runs" in "$COWARD.NAME$ runs away screaming." because it's boring. We don't want the user to have to read the exact same sentence every time he/she encounters that plot point.

We'll start setting up the code to load a thesaurus. Add a folder to your path named "Thesaurus".
The following code should be added to setUp(), right after thesaurus = new Thesaurus();
```
foreach (string file in Directory.EnumerateFiles("<your path>/Thesaurus/"))
{
    thesaurus.addWord(new WordExtensionParser().parse(new Lexer().lex(System.IO.File.ReadAllText(file))));
}

```

This will tell the thesaurus to assume all files in Thesaurus/ are synonym files.

Now, add a text file named v_run to Thesaurus/. Fill it with the following information:
```
#parent v_run
#tags generic
#word run
#word_past ran
#word_ing running
#word_present runs
```

Line by line:
```
#parent v_run
```
This tells the thesaurus that the current word is a synonym for the word in the file "v_run". Run is totally a synonym for run. Shut up.

```
#tags generic
```
Just like party members, words can have tags. For example, "sprint" is an intense version of "run". If we added "sprint", it might have "#tags intense" instead of "#tags generic". Run is pretty generic, though, so we'll use the tag generic.

Every word should have at least one generic synonym, because if the word replacer can't find a word with the tag you want, it will try to find one with a generic tag instead.

Now, we move on to defining every possible variation of the word:
```
#word run
#word_past ran
#word_ing running
#word_present runs
```
The word is run. The word in the past tense is ran. The word in the *ing* tense, whatever you call that, is running. The word in the present tense is runs. These variants will be used to generate the correct word for the situation.

Now, we'll add two synonyms, each in their own file.

v_sprint:
```
#parent v_run
#tags intense
#word sprint
#word_past sprinted
#word_ing sprinting
#word_present sprints
```

v_dash:
```
#parent v_run
#tags intense
#word dash
#word_past dashed
#word_ing dashing
#word_present dashes
```

Now, "run" has two synonyms, "sprint" and "dash", both of which are "intense".

To make "run" be replaced by a synonym, we have to mark it for replacement in the plot file. This is done by surrounding it in braces, like so:
```
<v_run intense>
```
This tells the word replacer to find a synonym for "run", hopefully an "intense" one, and insert it into the story.

Here's how it looks in the plot file:
```
#person HERO
    no_tag coward
#person COWARD
    tag coward
#text
$HERO.NAME$ charges around the corner and comes face to face with a goblin. The goblin cackles and draws its sword! $COWARD.NAME$ <v_run intense> away screaming. \^$COWARD.SEX.HESHE$ wets $COWARD.SEX.HISHER$ pants.

You have $RESOURCE.HEALTH$ health.
#option Stab the goblin
	continue_story stab_goblin
#option Give the goblin pie
	continue_story give_goblin_pie

#filter
	not_enough_resource HEALTH 20
	#option Drink a health potion
		continue_story drink_health_potion
#end
```

You'll notice that, when we actually run the project, the word is not the correct tense. We can correct the tense by adding a tense flag to the braces:

```
<v_run intense -present>
```

Now, the word should be the correct tense.