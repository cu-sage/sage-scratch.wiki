**Package** blocks<br>
**Class** public class Block<br>
**Superclass** Sprite

A Block is a graphical object representing a program statement (command) or function (reporter). A stack is a sequence of command blocks, where the following command and any nested commands (e.g. within a loop) are children. Blocks come in a variety of shapes and usually have some combination of label strings and arguments (also children).

The Block class manages block shape, labels, arguments, layout, and block sequence. It also supports generation of the labels and argument sequence from a specification string (e.g. "%n + %n") and type (e.g. reporter).

John Maloney, August 2009