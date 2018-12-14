A modal is a window overlay on the primary window. Modals interrupt the user flow by making it impossible to interact with the page when the modal is active. Modals hide the content by obscuring . This can be very annoying to users.

* You want to interrupt current process and catch the user’s full attention to something really important. For example to notify the user about some major changes to you service since the last login, tell the user that his login has expired and provide a login form to let him login again, warn the user about doing something that is not reversible etc.
* You need to display application preferences or other options that are “independent” from other pages. Placing them in an overlay saves the user a return trip to another page and makes it easy to get back to the original page where he came from.
* It is important to show additional or related content/options in context. E.g. user wants to view suggested products related to the one he is viewing without losing the current page. Another example is using modal overlays for showing larger versions of images and videos.
* You need to get input from the user. Overlays work well for showing forms for feedback, sign-up, contact, etc.
* Do not use Overlays for showing error or success messages (use same-page feedback messages instead), or for warning dialogs when you mean undo.
* Need usage case to determine if content should be set in a modal or page based on the complexity for the interaction.


Modals may be dismissed in 3 ways:

**Dismissal**
* Using the “x” in the upper right-hand corner of the Modal
* Pressing the ESC key
* Clicking / touching outside of the Modal area

**Sizing**
* Need to determine default sizing for various modal examples. Large, Medium, Small, Custom.

**Structure**
* **Header** - Include a heading within the Modal that mirrors the action or button that was clicked by the user. Headers include a close button “x” in the upper right-hand corner of the Modal.

* **Body** - The body content within a Modal should be as minimal as possible. Components that may be used in Modals include: Form fields, Text Area, Select, and Radio Buttons.

* **Footer** - The footer area of a Modal typically contains a set of buttons. Refer to button guidelines for usage.