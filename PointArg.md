**Package** blocks<br>
**Class** public class PointArg<br>
**Superclass** BlockArg

PointArg is the numeric argument on a block when the SAGE editor is in Design Mode. It controls the point value associated with the block.

![](http://i.imgur.com/VZJbDoj.png)

# Public Properties

_None_

# Public Methods

## PointArg(spec:_String_, defaultArg:_int_, menuName:_String_ = '')

Constructor for the PointArg class.

### Parameters

**spec**: The block's spec, which is its name; for example, "x position" is the spec associated with the x-position block. Spec names can be found in Specs.commands().

**defaultArg**: The integer default value of the argument.

**menuName**: Which menu the argument is associated with. By default, it's associated with an empty string (no menu).

***

## getSpec(): String

Returns the spec associated with the block that owns the PointArg.



