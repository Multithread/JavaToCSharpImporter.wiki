The IL is split into logical function blocks. i.e. MethodeCall, VariableAccess, TypeContainer.

Explanation of important IL classes:
### CodeBlock
Holds a list of ICodeEntry. Mostly to hold logical code blocks together. 
All code inside a method is one CodeBlock. And every If/Try/for has the code inside as one CodeBlock.

### TypeContainer
Contains information about the runtime Type usage of anything that has a type.
I.e. variables, parameter, fields or the method return type.
A TypeContainer contains something like this: "List<string[]>". It means some Type names "List" with a Generic Type names "string", who is also an Array.

### BaseType
Is most of the time inside a TypeContainer and links the real class or type to the usage of the type.
The TypeContainer can be something like "List<string[]>", while the BaseType would be "List" and for the Generic Type "string".