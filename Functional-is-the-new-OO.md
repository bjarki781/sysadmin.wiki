Not so long ago I started to notice the "shift." The trend of terminal
utilities that nominally belong to the suite of small pipe programs but 
are in fact *much* more involved. And a lot of colors (and even emojis.)
It feels like some marketing department got their hands on the UNIX philosophy.
Which I would maybe understand if anybody were making money...

Everything has to be functional. Ruby but functional (Elixir), C++ but functional (Rust).
Just no! It's just like the OO story! Open your eyes sheeple.


Also Rust. Rust sucks, like if you want a good type checked language, Just Learn Haskell.
It's much better. It supports *real* functional programming. The syntax is terse 
yet readable. You won't do any better with type safe C++ because C++ sucked from the start.
Even better, Go. It knows what it is, what it wants to do and what it shouldn't be able to do.

Take rg, fd, substrate (polkadot) and nix. They all share this weird
obsession with aesthetics. Searching with rg for a typo looks like fighting the wizard
of Yendor. Why? 

`grep` (and `-R`) was a **great** idea, executed perfectly 50 years ago. Don't mess with it, please.
We don't need 'finite automata' or 'linear time searching'. It's Just Echoing Lines
That Contain A Pattern. Keep it simple, sucker.
If you need something to respect your .gitignore, use `git grep` ... I thought that would
be an obvious one.

Actually I like fd. And the original did in fact suck. 
I was cleaning my system of nix the other day (don't ask)
```
fd nix
find . -name '*nix*'
```
obviously there is a _lot_ of power in the syntax but honestly, not worth it.

If a new tool looks to be 3 of these things
* 'functional'
* cli but with colors
* without manpages (only --help)
* installed through snap
* extremely easy to get running but then maintaining is hard
RUN.

