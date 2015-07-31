#The ExecEngine Service

***
The purpose of the ExecEngine is to maintain (selected) ampersand rules in (running) prototypes. This means that whenever a violation of such a rule is presented to the ExecEngine, it will execute some instructions that supposedly help to resolve the violation. The set of instructions that is being executed depend on the rule that is violated.

Example: Consider the following scriptlet, in which there is a rule that is to be maintained by a human actor:

     hasColor  :: Entity * Color  [UNI]       MEANING "An entity may have a color"
     hasParent :: Entity * Entity [UNI,ASY]   MEANING "An entity may have a parent"

     ROLE Barber MAINTAINS "Color inheritance"
     RULE "Color inheritance": hasParent;hasColor |- hasColor
     MEANING "An entity that has a parent has the same color as the parent."
     VIOLATION (TXT "Entity ", SRC I, " must be given the color ", TGT I)

The last four lines mean that actors that play the role 'Barber' are responsible for coloring entities such that this rule is not (or no longer) violated. The working instruction for maintaining the rule is specified by means of the `VIOLATION` statement. 

This rule could be maintained automatically, since every violation can be repaired by adequately coloring every entity that has a colored parent. The ExecEngine is an 'automated actor', or service, that is capable of doing this. The following scriptlet shows how the last four lines would need to be modified for this:

     ROLE ExecEngine MAINTAINS "Color inheritance"
     RULE "Color inheritance": hasParent;hasColor |- hasColor
     MEANING "An entity that has a parent has the same color as the parent."
     VIOLATION (TXT "{EX} InsPair;hasColor;Entity;", SRC I, TXT ";Color;", TGT I)

Notice that the working instruction syntax differs from the syntax that is used for human actors. In general, you should expect that for every role, the syntax might be different, depending on what actors of that particular role would understand.

***
## Further reading
* (to be done)

