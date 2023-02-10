# Basics
Here at Create Robotics you can program you robots with our own script language.<br>Here you can find all commands properly documented and a lot more!

To program a robot, let's say a Code Drone you first need a Code Editor Block.Right click it with a Program Item to get started!

Now we can start to code. Let's say we have a command called `testCommand` that takes one parameter from type ... let's make it simple: number.
```
robot.testCommand(5);
```
Easy, right? Don't forget the `;` at the end of each command!

Now something a bit harder:<br>Let's say we have `testCommand2` that takes two parameters from type number and one from type item. Parameters are seperated by a `,`.<br>Try it yourself first!
```
robot.testCommand2(5, 8, minecraft:diamond_block);
```
What you can do now is add math to number parameters:
```
robot.testCommand2(5, 2 + 2 * 3, minecraft:diamond_block);
```
And what is `2 + 2 * 3`? Yes, `8`!<br>The math system follows basic algebraic rules (parentheses before multiplication/division before addition/subtraction)

Wasn't too hard, right?
### Supported math equations
> Addition: `3 + 3`

> Subtraction: `3 - 3`

> Multiplication: `3 * 3`

> Division: `3 / 3`

> Power: `3 ^ 3`

> Square root: `sqrt(5)`

> Sine, Cosine and Tangent: `sin(3)`, `cos(3)` and `tan(3)`

> And of course parentheses: `(1 + 3) * 5` `= 20 and not 16`

These are all basics you should know! Let's get to something harder.
## Variables
Our script language also supports variables!

Let's say you have a variable called `myVar`. This is how you can you use that variable in your code:
```
robot.testCommand(${myVar} + 8);
```
## Defining own variables
There are three types of variables: `internal`, `private` and `public`.<br>Note that when there are `default`, `private` and `public` variable with the same name it will first try to get the `internal`, if it doesn't exist the `private` and if that also doesn't exist the `public`.
> `internal` variables are default variables you *can't* edit or overwrite.

> `private` variables are variables private to only the robot executing it.

> `public` variables are shared between all robots. Editing one affects all robots using it.

So how do you define your own variable?
```
private myVar = 8;
```
That's it! But let's say you want to add `3` to `myVar`. How would you do that?
```
private myVar = ${myVar} + 3;
```
# Defaults
The mod has some default (predefined) commands, variables etc.<br>Find all of them here:
## Default Parameter types
There aren't really "arguent types" in our script language. Everything here is just text (`String`). But most commands expect a specific formatted parameter.<br>All of them are listed here, as easy to understand as possible:
> `optional[something]`: an optional parameter. Can be of type `something` or empty. This one is a bit more advanced so here's an example:<br>
> Let's say that `robot.testCommand3` takes a `number` and an `optional[number]`. That means that you can use `robot.testCommand3` in two different ways:
> ```
> robot.testCommand3(5);
> robot.testCommand3(5, 8);
> ```

> `number`: A floating-point number with max 15 digits after the `.`, equivalent to the data-type `double` used in many programming languages.

> `item`: A text representing the registry value of a minecraft item like `minecraft:diamond` or `robotics:tin_ore`

> `direction`: A text representing a direction. Can be `Direction.UP`, `Direction.DOWN` and all compass directions like `Direction.NORTH`. Equivalent to an `enum` used in many programming languages.
## Default Commands
### robot.goTo
**Description:**<br>
> Makes the robot pathfind to the given coordinates

**Parameters:**
> * `number` the x Position to go to<br>
> * `number` the y Position to go to<br>
> * `number` the z Position to go to<br>
### robot.getItems
**Description:**<br>
> Makes the robot get items from the container at the given coordinates.<br>The robot needs to be in a 4 block radius of the container to be able to access it.

**Parameters:**
> * `number` the x Position of the container<br>
> * `number` the y Position of the container<br>
> * `number` the z Position of the container<br>
> * `optional[item]` the item to take out of the container
### robot.pushItems
**Description:**<br>
> Makes the robot push items into the container at the given coordinates.<br>The robot needs to be in a 4 block radius of the container to be able to access it.

**Parameters:**
> * `number` the x Position of the container<br>
> * `number` the y Position of the container<br>
> * `number` the z Position of the container<br>
> * `optional[item]` the item to put into the container
### robot.punch
**Description:**<br>
> Makes the robot punch on the block or entity at the specific coordinates.<br>The robot needs to be in a 4 block radius of the position to be able to punch it.

**Parameters:**
> * `number` the x Position of the position to punch<br>
> * `number` the y Position of the position to punch<br>
> * `number` the z Position of the position to punch<br>
> * `optional[direction]` the direction to punch to<br>
> * `optional[item]` the item to punch with
### robot.use
**Description:**<br>
> Makes the robot right click on the block or entity at the specific coordinates.<br>The robot needs to be in a 4 block radius of the position to be able to right click it.

**Parameters:**
> * `number` the x Position of the position to right click<br>
> * `number` the y Position of the position to right click<br>
> * `number` the z Position of the position to right click<br>
> * `optional[direction]` the direction to right click to<br>
> * `optional[item]` the item to right click with
### robot.wait
**Description:**<br>
> Makes the robot wait for a specific amount of time

**Parameters:**
> * `number` the time to wait in milliseconds
### robot.waitForRedstoneLink
**Description:**<br>
> Makes the robot wait until it gets a redstone link signal

**Parameters:**
> * `item` the first frequency of the redstone link signal
> * `item` the second frequency of the redstone link signal
## Default Variables
### xPos
**Description:**<br>
> Returns the x position of the robot as `number`
### yPos
**Description:**<br>
> Returns the y position of the robot as `number`
### zPos
**Description:**<br>
> Returns the z position of the robot as `number`