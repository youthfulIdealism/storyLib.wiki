# Pronoun packages
Pronoun packages help the word replacer  fill in pronouns--words like he, she, they, him, or her. The library comes with two default pronoun packages--Male and Female.

The pronoun package for a character can be accessed from a plot file using the SEX variable. The SEX variable has variables of its own: 

Variable | Male Returns | Female Returns |
| --- | --- | --- |
| SUBJECTIVE | he | she |
| OBJECTIVE | him | her |
| POSESSIVE | his | hers |
| POSESSIVE_ODD | his | her |
| REFLEXIVE | himself | herself |
| HESHE | he | she |
| HIMHER | him | her |
| HISHERS | his | hers |
| HISHER | his | her |
| HIMSELFHERSELF | himself | herself |

For example, if you had a character with the role SOMEBODY and wanted to access "he" if SOMEBODY is male and "she" if SOMEBODY is female, you could use the following in your plot file:
```
$SOMEBODY.SUBJECTIVE$
```
The following would also work:
```
$SOMEBODY.HESHE $
```

# Adding Pronoun packages
Custom pronoun packages can be added by implementing the PronounPackage class and passing it to PartyMember's constructor. For example, if you wanted to add a pronoun package for robots, it might look something like this:
```
    public class Robot : PronounPackage
    {
        /**
         * he/she
         * */
        public override string subjective { get; protected set; } = "it";

        /**
         * him/her
         * */
        public override string objective { get; protected set; } = "it";

        /**
         *  his/hers
         * */
        public override string posessive { get; protected set; } = "its";

        /**
         *  his/her
         * */
        public override string posessive_odd { get; protected set; } = "its";

        /**
         *  himself/herself
         * */
        public override string reflexive { get; protected set; } = "itself";
    }
```

Making a character use the robot pronoun package would then simply be a matter of passing one to the PartyMember on construction:
```
PartyMember robot= new PartyMember("X1t5LI", new Robot());
```