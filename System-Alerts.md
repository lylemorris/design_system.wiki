The system needs to make users aware of status updates related to the functionality of the application so the user can take the required action. There are different types of System Alert Messages:

* Passive Alerts
* Contextual Error or Success Messages
* Failure to Load Errors

System/Disruptive Alerts’ require users to respond or acknowledge the alert by making a choice or confirming an action. These alerts are appropriate for system, application, page or module-level messages that need to be acknowledged or acted upon by the user. Since ‘Disruptive Alerts’ require user action prior to continuing, they should present as a modal with the underlying page grayed out.


There are four types of ‘Passive Alerts’ based on the severity of the consequences or user’s’ action.

* **Informational** – Provides information only. It is optional to include a link for user to take action. They may not require any user action except acknowledgement. If the information requires action from the user, the warning message box stays open, and a ‘Close’ icon x works as an exit point to dismiss this message. If the information doesn’t require action from the user, the warning message may stay open for 15 seconds and fade out from the page automatically.
* **Warning** – Alerts the user about a condition or situation that requires the user’s decision or input. A warning message on a modal dialog box offers users a few discrete choices. Typically, users can confirm they want proceed with the action, indicate how they want to proceed or cancel the action altogether.
* **Critical** – Advises users of a serious problem that requires their intervention or correction to resolve. ‘Critical Alerts’ can include failure of a selected action or of the application in general.
* **Success** – Provides positive feedback about the results of a user action. ‘Success’ messages are recommended when page navigation is not involved with the action (for example, when the user clicks ‘Save’, and the save is successful, or a form is submitted and no other visual feedback is available).

## Contextual Error or Success Messages
‘Contextual Error’ or ‘Success’ message is presented next to a control or section of a form that has a problem, such as incorrect data, and provides specific instructions to solve the problem.

**Failure to Load Errors**
‘Failure to Load Errors’ prevent the application from loading the contents of a particular area such as data table, chart or on the entire page.  In these cases, the failed area is replaced with a message that indicates the failure to load and any corrective action the user can take to try to load it again.