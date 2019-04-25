This is just a basic outline to be filled in maybe someday.
* Need to formalize a way to define optimizations. Nobody wants hardcoded optimizations.
* Same thing with "gluecode." Gotta formalize transferring registers, adhere to formats (uint16, vs uint17, for example, with the latter having carry flag).
* Gotta define arguments on the stack
* Custom defined functions and their arguments need to be defined.
* Track state so we know stuff like, "hey, this is always has the bottom three bits reset, so adding 1 to 7 won't overflow anything!" or "this is always on an 8-bit range; we can use 8-bit registers!"
* Come up with a way to define constants and include external files.
* Support strings and data, as well as various data types.
* Convert blocks (If, While, For, etc) to using GotoIf.
* Detect when `-` is negation or subtraction.
* Come up with an easier way to define functions and their implementation(s).
* In-line assembly!
* Start with an AST, not Shunting Yard!
* Dead code pruning!


I am hoping that this can be made to convert from many languages to Z80 :)
Thanks!