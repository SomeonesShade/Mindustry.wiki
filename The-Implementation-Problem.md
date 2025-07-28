This is a problem that deals on the secondary effects that affect which balancing decisions are more likely to be accepted.  
### Subsets:  
Developer Side:  
- Game Dev Appeal  
- Code Implementability   ^e82a0e

Community Side:  
- General Backlash  
- Schematic Map Breaking  
- The Necessary Evil  

### Developer Side
#### Game Dev Appeal

A balance change is like a suggestion post, so a lot of the considerations come from the developer's list.
[Mindustry-Suggestions, Why I haven't implemented your suggestion yet](https://github.com/Anuken/Mindustry-Suggestions#why-i-havent-implemented-your-suggestion-yet)
```
## Why I haven't implemented your suggestion yet
Because most suggestions are bad. The overwhelming majority are rejected because they fall into one (or more) of the categories below:

- It's too niche or not sufficiently useful to warrant adding to the game.
- It is infeasible to implement or not worth the effort.
- It's just a bad idea and would negatively impact the game.
- It's _not_ a bad idea, but I don't have time to implement it or have different priorities - usually, suggestions like this get the "candidate" tag.
- It's one of the things I have explicitly mentioned in the list at the end.
- It's already in the game and you didn't notice.
- It is written in a language I don't understand.
- It is incomprehensible or poorly written.
```
The first 3 are your major considerations
- It needs to be impactful
- It needs to be code implementable *(see: Code Implementability [[The-Implementation-Problem#^9e52a5|code link]]*

[Mindustry-Suggestions, A few things you shouldn't suggest](https://github.com/Anuken/Mindustry-Suggestions#a-few-things-you-shouldnt-suggest)
```
## A few things you shouldn't suggest
##### These have been proposed many times already, and I won't be adding them.
- Mechanics that increase game speed (fast-forward)
- New planets
- Teleporters
- Underground map layers
- Trains, or any transportation system that uses something analogous to rails
- Item-liquid junctions
- Controller support (_this has already been attempted and does not work well with Mindustry_)
- Turrets on top of cores, or similar "merged behavior" blocks like turrets with drills
- Built-in cloud sync
- Any kind of account system
- Additional configuration of blocks, such as I/O side configuration
- Configuring drill outputs or selecting which resource to mine
- Carrying aircraft with naval units
- Preview of unit paths or waves
- Any sort of string allocation in logic - copying strings to variables, splitting strings, etc
- Allied teams
- Bringing back overflow-sorter chaining
- Anything involving bringing back the old formation command system
```

#### Code Implementability

^9e52a5

If your balance change is hard to code in, it will not happen. Certain balancing decisions 