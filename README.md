# What can I tell from a game recording?

I'm Sebastian, an information security master's student. I started building [Surge](https://github.com/seaboose/Surge) because I wanted to see how a game decides that a player moved too far.

In [one run](https://seaboose.me/investigation/) I deliberately changed the character's speed. The character moved 20 cm in a step where the walking rule allowed about 16.17 cm. That looked like an easy call until I asked myself what would happen if the player had dashed between the two samples. Now the first thing I check is whether the rule even applies.

## A couple of questions I keep coming back to

**What happens at the exact instant a cooldown ends?** In [Insight](https://github.com/seaboose/Insight) I compare two compiled versions of a small example. I like this one because I can write down my prediction before I look at the instructions.

**Would I trust a practice question I didn't write?** [StudyStep](https://github.com/seaboose/StudyStep) lets me put an answer next to the passage it came from. Sometimes the quote is real and the answer still needs work.

[Explore the projects](https://seaboose.me/) · [How I checked a Windows restore that seemed to fail](lab-recovery.md)

## Where does AI fit in?

One place I use Codex is working through how an address in a compiled file relates to what I can observe while a program runs. I find it easier to learn when I can check the explanation against a small example I control.

Codex has also helped me implement changes and run tests. I keep my own observations separate. For example, I followed a link in an early Surge report and found the fire event on tick 123. I still had to ask what that link would do if two events shared the tick.
