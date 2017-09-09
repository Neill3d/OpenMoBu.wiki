 When I'm making a prototype or sample, it's done in a hurry and without any thinking of further prospect.
But let's say we want to use something for production or so. In that case we should think about at least two important things:
* if the algorithm is quite stable in different scenes and situations. How to test it, some kind of unit testing ?
* very often we will need to use it in a batch execution, because users in motionbuilder very often are working with tons of data and files.
* share parts of the algorithm in other scrips or scenarios, make combinations of scenarios

Before I start, a few words about legent:
Action script - I call a script that executes once
Tool script - a UI tool that could have buttons to execute different actions and visual elements to change options

 And I propose a fundamental way for such criteria
Let's separate tool and logic. I've reorganized my repo to have Lib folder and Actions, Tools folders. In Lib I'm putting a class that implements logic part and could be developed in combination with a tool, but in future could be attached to an action scenario or could be used in batch tool / scenario (even to run on mobu startup)
 
### Unit testing tool
That could help to run scenarios through a batch of test scene files. Scenarios should be implemented on top of tested logic.