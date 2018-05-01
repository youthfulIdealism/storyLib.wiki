The Thesaurus will automatically replace words put in angle brackets with loaded synonims:
```
Spot <v_run> at the ball.
```

Tags can be included in the angle brackets to define exactly what emotional tone should be used in the replaced word:
```
Spot <v_run intense> at the ball.
```

To change the tense of the word, add a tense flag:
```
Spot <v_run -past> at the ball.
```

Synonyms are defined with the following format:
```
#parent some_other_word
#tags tag tag tag
#word word
#word_past worded
#word_ing wording
#word_present words
```