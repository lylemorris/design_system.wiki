Indicating clearly required or optional fields on a form tells the user what needs to be filled in to complete the form. If most of the form fields are optional, use the text (Required) next to each applicable field to indicate required fields. Below are the 3 guiding principles for required fields:

* Keep the form simple. Avoid optional input fields in forms if possible and don’t ask users to provide useless information. Ideally, there should not be a need to indicate whether inputs are required or optional.
* Show the required/optional indicators next to field labels to make it easier to scan the form and see what information needs to be given.
* Placeholder text within the form field itself offers an unobtrusive opportunity to include optional labels. This approach leaves the form layout intact and doesn’t require the construction of additional styles.

**Why not use the asterisk symbol?**
The asterisk symbol is a potentially ambiguous icon without a clear semantic meaning. Analog typesetters have historically used asterisks to indicate omissions or footnotes, but this convention doesn’t map neatly to its use on the web.  While explanatory text such as “* indicates a required field” can help resolve this ambiguity, this creates visual noise and adds another visual element that users have to scan. UX best practices dictate that when an icon lacks a single clear symbolic meaning, it should be supplemented with or replaced by a label.

Also, asterisks are unfortunately still not consistently handled by screen readers. Depending on the software package and user settings, asterisks are either ignored or read out loud as “star”.

## Majority Rules
If most questions on a form require an answer, indicating all required fields would add unnecessary clutter to the form. In this case, indicate the fields that are optional using “Optional” text next to the optional field labels.

If most of the form fields are Optional:

* Use the text “Required” next to each applicable field to indicate required fields.
* Consider bolding the required field label.

If most of the form fields are Required:

* Use text “Optional” after optional field labels to indicate optional fields.

Since the majority of the form fields are optional, you should only highlight the required fields. In this example the text “Required” follows the field label which is also semi-bold. Also keep in mind if all your form fields are optional then what is the value?

Handle missing required inputs with error messages.

Below are examples of additional form elements that leverage the correct application of required fields.