Transitions are used to connect two operations in order to represent the execution flow of the plan from one operation to the other.

## Adding a transition
You can add a transition in one of the following ways:
Click the "Connect" icon located above the operations palette in the top-right corner.
Drag and drop from the starting operation to the destination operation for the transition.

## Configuring a transition
Once the transition is created, specify its configuration details in the detail view at the bottom right:

**Label**: Add a label for the transition; this will be visible in the diagram.
Condition type: Select the condition type for the chosen transition: Success (default), Success with condition (If), Success without matching condition (Else), or Error (Exception).

You can define several condition types for a transition:
### Success
This transition is taken unconditionally. If the activity completes successfully, the flow always proceeds to the activity pointed to by the transition. This is the default condition for transitions.

### Success with condition
Specify a custom condition using the expression editor. If the activity completes successfully and the condition evaluates to true, the transition to the target activity is taken.

### Success without matching condition
This transition is taken when the activity completes successfully, but only if no other transition is taken. This option is useful when multiple conditional transitions are drawn to other activities. This condition type allows you to handle cases not covered by the conditions of other transitions.

### Error
This transition is taken if an error occurs during the processing of the activity.

Error transitions
Error transitions are taken when an error occurs during the processing of an activity or a composite. When an activity or a composite generates an error, none of the success conditions are taken into account; only the error transition is executed.