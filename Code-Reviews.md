Code review is a tool to improve software quality by discussing software before it is released into the wild. The end goal of a code review is a comment with a :+1: from a peer. This confirms that another human took some time to consider the code and didn't see anything obviously bad.

### Blockers

A reviewer is granted the authority to block a software release. The best cause to do so is by demonstrable quality regressions. Examples:

* Security concerns
* Unreasonable new surface area to support
* A bug observed in reading code
* A bug observed in testing
* Inadequate error handling
* Typos
* Excessive debugging statements

### Suggestions

Most opinions about code are subjective. Dialogue is encouraged but arguing is not. Examples:

* Questions about code intent
* Requests for code comments
* More idiomatic way of writing a function
* More direct way of implementing a feature

But we still aim for a strong bias towards a contributor landing a patch. This is because software is malleable so we can always revert changes or produce another patch when problems do arise.

### Conflict Resolution

If conflicts do arise the core team can help with a resolution. You can ask the core team:

* To assign another peer reviewer
* To assign a project maintainer not involved in the patch to make a final call