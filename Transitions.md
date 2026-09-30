Transitions are used to connect two operations in order to represent the execution flow of the plan from one operation to the other.

## Adding a transition
You can add a transition in one of the following ways:
Click the "Connect" icon located above the operations palette in the top-right corner.
Drag and drop from the starting operation to the destination operation in order to create the transition.

## Configuring a transition
Once the transition is created, specify its configuration details in the detail view at the bottom right:

### Label
Add a label for the transition; this will be visible in the diagram.

### Condition type
Select the condition type for the chosen transition. Condition types for a transition are:

### Success (default)
This transition is taken unconditionally. If the operation completes successfully, the flow always proceeds to the operation pointed to by the transition. This is the default condition for transitions.

### Success with condition (If)
Specify a custom condition using the expression editor. If the operation completes successfully and the condition evaluates to true, the transition to the target operation is taken.

### Success without matching condition (Else)
This transition is taken when the operation completes successfully, but only if no other transition is taken. This option is useful when multiple conditional transitions are drawn to other activities. This condition type allows you to handle cases not covered by the conditions of other transitions.

### Error (Exception)
Error transitions are taken when an error occurs during the processing of an operation or a composite. When an operation or a composite generates an error, none of the success conditions are taken into account; only the error transition is executed.