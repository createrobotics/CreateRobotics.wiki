# The Robot Programming Mechanic
Here at Create Robotics you can program you robots with our own script language.<br>Here you can find all commands properly documented and a lot more!
## Basics
To program a robot, let's say a Code Drone you first need a Code Editor Block.Right click it with a Program Item to get started!

Now we can start to code. Let's say we have a command called `testCommand` that takes one argument from type ... let's make it simple: number.
```
robot.testCommand(5);
```
Easy, right? Don't forget the `;` at the end of each command!

Now something a bit harder:<br>Let's say we have `testCommand2` that takes two arguments from type number and one from type item. Arguments are seperated by a `,`.<br>Try it yourself first!
```
robot.testCommand2(5, 8, minecraft:diamond_block);
```
What you can do now is add math to number arguments:
```
robot.testCommand2(5, 2 + 2 * 3, minecraft:diamond_block);
```
And what is `2 + 2 * 3`? Yes, `8`!<br>The math system follows basic algebraic rules (parentheses/brackets before multiplication/division before addition/subtraction)

Wasn't too hard, right?
### Supported math equations
> Addition: `3 + 3`<br>
> Subtraction: `3 - 3`<br>
> Multiplication: `3 * 3`<br>
> Division: `3 / 3`<br>
> Power: `3 ^ 3`<br>
> Square root: `sqrt(5)`<br>
> Sine, Cosine and Tangent: `sin(3)`, `cos(3)` and `tan(3)`<br>
> And of course parentheses/brackets/however you call them: `(1 + 3) * 5` `= 20 and not 16`

These are all basics you should know! Let's get to something harder.
## Variables
WIP
## Defining own variables
WIP
## Commands
WIP