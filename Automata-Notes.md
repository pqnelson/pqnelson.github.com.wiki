# Motivation 

A finite automaton is a formal system which we may think of as either a
table or a graph.

It remembers only a finite amount of information. 

*Remark.*
This finite memory is a feature though.
We cannot tell if two programs do the same thing. But we can tell if two
automata perform the same thing or not. Finiteness of memory permits
this to happen. (End of Remark)

Informations is represented by its *state*. 

State changes in response to *inputs*.

We have rules which tell us how states change, called *transitions*. 

So, just have caution: inputs **do not** describe state, they describe
the transitions we take.

## Applications

We can use finite automata for both design and verification of circuits
and communication protocols.

They're wonderful for many text-processing applications (e.g., regular
expressions).

Automata play a critical part in compilers.

But what's more: automata describe simple patterns of events, which is
interesting just philosophically.

## Example: Tennis

The scoring system is arcane. A "match" consists of 3-5 sets. And a
"Set" consists of 6 or more games.

How does a "game" work in Tennis?
One person serves throughout the game. To win a game, you must score at
least 4 points. But you must also win by at least 2 points.

We will use inputs `s` ("server wins point") and `o`  ("opponent wins point").

It is common to represent a finite automata by a graph, nodes represent
states and edges represent transitions. 

The state is `<server>-<opponent>` and each player has `Love`, `15`,
`30`, and `40` points - in that order.

When both players are tied and have at least 3 points, they are in the
`deuce` state. The `deuce` state doesn't remember the history of the
game. It just results in either `Advantage In` (`in` referring to the
server) if the server scores a point, or `Advantage Out` if the opponent
scores. These new states either results in a victory or a return to `deuce`.

```
digraph {
    rankdir=LR;
        
    node [style="invis"]; start;
    node [shape="doublecircle" style=""] "Server Wins" "Opponent Wins";
        
    node [style="" shape="circle"];
    start -> "Love" [label="start"];
    "Love" -> "15-Love" [label="s"];
    "Love" -> "Love-15" [label="o"];
    "15-Love" -> "30-Love" [label="s"];
    "15-Love" -> "15-All" [label="o"];
    "Love-15" -> "15-All" [label="s"];
    "Love-15" -> "Love-30" [label="o"];
    "30-Love" -> "40-Love" [label="s"];
    "30-Love" -> "30-15" [label="o"];
    "15-All" -> "30-15" [label="s"];
    "15-All" -> "15-30" [label="o"];
    "Love-30" -> "15-30" [label="s"];
    "Love-30" -> "Love-40" [label="o"];
    "Love-40" -> "Opponent Wins" [label="o"];
    "40-Love" -> "Server Wins" [label="s"];
    "Love-40" -> "15-40" [label="s"];
    "15-30" -> "15-40" [label="o"];
    "15-30" -> "30-All" [label="s"];
    "30-15" -> "30-All" [label="o"];
    "30-15" -> "40-15" [label="s"];
    "40-Love" -> "40-15" [label="o"];
    "40-15" -> "Server Wins" [label="s"];
    "40-15" -> "40-30" [label="o"];
    "30-All" -> "40-30" [label="s"];
    "30-All" -> "30-40" [label="o"];
    "15-40" -> "30-40" [label="s"];
    "15-40" -> "Opponent Wins" [label="o"];
    "40-30" -> "Server Wins" [label="s"];
    "40-30" -> "Deuce" [label="o"];
    "30-40" -> "Deuce" [label="s"];
    "30-40" -> "Opponent Wins" [label="o"];
    "Deuce" -> "Ad-in" [label="s"];
    "Deuce" -> "Ad-out" [label="o"];
    "Ad-in" -> "Server Wins" [label="s"];
    "Ad-in" -> "Deuce" [label="o"];
    "Ad-out" -> "Opponent Wins" [label="o"];
    "Ad-out" -> "Deuce" [label="s"];
}
```

## Accepting Inputs

Given a sequence of inputs ("input string"), we start in the start state
and follow the transition from each symbol in turn.

Input is "accepted" if you wind up in a final ("accepting") state after
all inputs have been read.

So in tennis, we could have an input string `sososososososs` where the
server and opponent win alternate points, until ultimately the server
wins. 

## Language of an Automaton

**Definition.** The set of strings accepted by an automaton `A` is the
"language" of `A`. We denote this `L(A)`. (End of Definition)
  
So the language of tennis, for example, is generated `{s, o}` provided
the string results in a final state (someone wins).   

# Deterministic Finite Automata

**Definition.** An "Alphabet" is any finite set of symbols. (End of definition)

Examples: ASCII, Unicode, `{0,1}` (binary), among others. For tennis we
used `{s,o}` as the Alphabet.

**Definition.** A "String" over an alphabet Σ is a list, each element of
which is a member of Σ. We denote the set of all strings over Σ by Σ* (End of Definition)

So `011` is a string over bits. It's also a string over the ASCII
alphabet. 

**Definition.** The "Length" of a string is its number of
positions. (End of Definition)
  
**Definition.** The "Empty String" is the string without any letters,
denoted as `ϵ` throughout. (End of Definition) 

**Example.** Consider `{0,1}* = {ϵ, 0, 1, 00, 01, 10, 11, 000, 001, ...}`.
We do not distinguish the string `0` from the symbol `0` in its
alphabet. Most languages distinguish these two. For example, C has `'0'`
denote the symbol and `"0"` denote the string.

**Definition.** A "Language" is a subset of Σ* for some alphabet Σ. (End of Definition)

**Example.** The set of strings over `{0,1}` with no two consecutive
`1`. So this looks like `L = {ϵ, 0, 1, 00, 01, 10, 000, 001, 010, 100, 101, ...}`.

*Puzzle.* Observe, if `n` is the length of a string in `L`, we have
f(`n`) be the number of strings with that length. So f(0)=1, f(1)=2,
f(2)=3, f(3)=5, and so on. What is a closed form expression for f(`n`)?
(End of Puzzle)

## Formalism

We have a formalism for defining languages consisting of:

1. A finite set of "States" (denoted `Q` typically)
2. An "Input Alphabet" (Σ traditionally)
3. A "transition function" (denoted δ)
4. A "Start State" (denoted `q0` in `Q`, usually subscripting the 0)
5. A set of "Final States" (a subset `F` of `Q`)

Note that "Final" and "Accepting" are synonyms in Automata.

### Transition Function

It takes two arguments: a state and an input symbol. Then
δ(*q*, *a*) is the state the automata goes to when it is currently in state
*q* and input *a* is received.

Note: we always have a next state. But sometimes we have a "dead
state". In tennis, when e.g. the server wins, the transition function
would always return to the server.
