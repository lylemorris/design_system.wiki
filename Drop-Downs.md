Drop-Downs clearly have their place in effective web design. However, their overuse and misuse creates many usability problems and confusion. Designers employ Drop-Downs for a variety of different purposes, including:

* **Command menus** – which initiate an action based on the selected option.
* **Navigation menus** – which take users to a new location.
* **Form filling** –  which lets users select an option to enter into a form field.
* **Attribute selection** – which lets users choose a value from a menu of possible values.

Although originally the terms “drop-down box” and “drop-down menu” were used interchangeably, over time a functional distinction has emerged between the two. Today, drop-down menus mostly cover the first two uses of Drop-Downs (navigation and list of commands), whereas drop-down boxes are often the method of choice for form fill-in and attribute selection.

Drop-Down boxes generally look different than drop-down menus: they have a drop-down arrow next to them and are used to select attributes or enter form data. This control tends to be supported by a field label or a title that takes the position of the first item in the drop-down box, so that it can be seen before making a selection. Although MacOS and Windows have different drop-down implementations, in both cases the command menus are different from the attribute-selection menus. In fact, the Macintosh Human Interface Guidelines explicitly recommends to not use drop-down menus for commands.

Drop-Downs do have their advantages. First, they conserve screen space. Because they are a standard widget (even if an unpleasant one), users know how to deal with them. And, when used in forms and for attribute selection, drop-down boxes prevent users from entering erroneous data, since they only show legal choices.

Despite these advantages, web usability would increase if designers used drop-downs less often. To that end, here are some design guidelines for drop-downs:

Avoid interacting menus, wherein the options in one menu change when users select something in another menu on the same page. Users get very confused when options come and go, and it is often hard to make a desired option visible when it depends on a selection in a different widget.

Gray out any unavailable options instead of removing them: any items that cannot b­­e selected should remain in view. For extra UX credit, consider showing a short balloon help message if users hover over a grayed-out option for more than a second, explaining why that option is disabled and how to make it active.If disabled items are removed, the interface loses spatial consistency and becomes harder to learn.

Very long drop-downs that require scrolling make it impossible for users to see all their choices in one glance. They also require careful steering of the mouse so that it does not leave the drop-down. (This is an instance of the steering law, which says that the time it takes a user to steer a pointing device through a tunnel depends on the length and the width of the tunnel: the longer and narrower the tunnel, the more time it takes users to move the pointer from one end to another. The steering law is derived from Fitts’ law, which we discuss in our Human-Computer Interaction course.)Resist the temptation to include many items whenever possible. If you have many items, consider alternative ways of presenting them — such as HTML lists of traditional links or mega menus, which are two dimensional instead of linear and offer easier mouse management and also faster average reach time to items inside.

Too Few Options, when a drop down box has less than 7 options it suffers from a lack of up-front information. The user has to click in order to see available options. In this case you should use radio buttons. Your users will be able to immediately scan how many options they have and what each of those options are, without clicking (or typing) anything to reveal this information.

Avoid drop-down boxes when typing may be faster. Typical situations include lists of states or countries, such as for U.S. mailing addresses. It is much faster for users to simply type, say, “NY,” than to select a state from a scrolling drop-down. Free-form input into fields with restricted options does require data validation on the backend, but, from a usability perspective, it’s often the best way to go. (This is one of our ecommerce-usability guidelines because of the many errors we observed in checkout forms with state drop-downs.)

Avoid drop-down boxes for data that is highly familiar to your users, such as the day, month, or year of their birth. Such information is often hardwired into users’ fingers, and having to find these options in a long menu is tedious, breaks the previous guideline, and can create even more work for users.

Keep the menu label or description in view when the drop-down is open. Menu titles provide scope and direction by reminding users what they are choosing. Whenever the labels are obscured or removed when the menu is open, users must recall what they need to select before they can take action. Plan for interruptions that can disrupt the user’s task at any time.

Keep global navigation options out of drop-down menus on desktop. Burying your site’s top-level categories can be detrimental to user success on any site.

Support keyboard input to navigate within a drop-down. Drop-downs (both menus and boxes) should support not only mouse input, but keys as well. In drop-down menus, access keys should enable users to quickly select a visible option without using the mouse. In a drop-down box, users should be able to type a letter and quickly navigate to options starting with that letter.These alternative options will alleviate some of the problems caused by long drop-down lists, and also improve accessibly for blind users.

## Multiple Select Dropdown
The multiple select drop down provides the user with a standard dropdown, but rather than selecting a single option the user is able to select multiple options with the checkbox. This component has many applications and is popular in customizing viewable content using filters. The multiple select drown down can be customized based on experience. Some of the examples are shown below.

The default multiple select dropdown components is a combination of a Dropdown menu and checkboxes. When a single (or two) items are selected the options will be displayed in the input depending upon width. If more options are selected that will not fit in the determined input width, data labeling should indicate to the user how many items are select in this component.

**Multiple Select Dropdown with Search Option**
The multiple select dropdown can be customized with various over inputs. If you are dealing with a lot of data options using a search input will provide a quick and easy data selection for the user  rather than continuously scrolling.

**Multiple Select Dropdown with Bucketed Items**
The multiple select dropdown can be customized with bucketing the selected options for easy user visibility especially dealing with a large about of selectable options. This option will help reduce the user spending time scrolling through the data to determine what has been selected.

