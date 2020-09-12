This page discusses why I use raw pointers and why I should use smart pointers

Why raw pointers:
- A closed system meaning I can control memory management
- I didn't really see smart pointer's uses and kinda underestimate smart pointers's role in these low level data structures

Why smart pointers:
- No reasons yet

At first when I started writing this library, I thought to myself, this will be a closed system, I can control all the aspect of this library, therefore leakage won't be possible and everything will be fine and dandy.

That is true, I managed to code up the whole thing with zero leaks.

I tried to search for an answer to why use smart pointers to these data structures and found an answer I (kinda) liked

[C++ Linked list using smart pointers](https://stackoverflow.com/a/36675943)

It discusses why we don't uses smart pointers for low level data structures