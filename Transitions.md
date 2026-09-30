Transitions are used to connect two operations in order to represent the execution flow of the plan from one operation to the other.

## Adding a transition
You can add a transition in this way:
Click the "Connect" icon located above the operations palette at the top-right.
Then drag and drop from the starting operation to the destination operation in order to create the transition.

## Configuring a transition
Once the transition is created, specify its configuration details in the details view at the bottom right.

### Label
Adds a label for the transition; this will be visible in the diagram.

### Condition type
Select the condition type for the chosen transition. Condition types for a transition are described below.

#### Success (default)
This transition is taken unconditionally. If the operation completes successfully, the flow always proceeds to the operation pointed to by the transition. This is the default condition for transitions.

#### Success with condition (If)
Specify a custom condition using the expression editor. If the operation completes successfully and the condition evaluates to true, the transition to the target operation is taken.

#### Success without matching condition (Else)
This transition is taken when the operation completes successfully, but only if no other transition is taken. This option is useful when multiple conditional transitions are drawn to other operations. This condition type allows you to handle cases not covered by the conditions of other transitions.

#### Error (Exception)
Error transitions are taken when an exception is thrown during the processing of an operation and the exception is an instance of the given exception class. When an operation generates such an error, none of the success conditions are taken into account; only the error transition is executed. The exception variable makes the exception object available for subsequent operations and transitions.