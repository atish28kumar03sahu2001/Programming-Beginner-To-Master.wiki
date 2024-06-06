## Form Tag In HTML [Click Here1](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/4695b78a37103e12b2b754ad53fbe2f9173b5d27/HTML/HTM15.html) [Click Here2](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/4695b78a37103e12b2b754ad53fbe2f9173b5d27/HTML/HTM16.html)

`<form>` Represents an HTML form used to collect user input.

`<label for="name">` Creates a label for a form element. The for attribute associates the label with an input element by matching its value with the input element's id.

`<input type="text">` Creates a single-line text input field.

`<input type="submit" value="submit form">` Creates a submit button that sends the form data to the server.

`<input type="color">` Creates an input field for selecting a color.

`<input type= "date">` Creates an input field for selecting a date.

`<input type="email">` Creates an input field for entering an email address. It performs basic validation of the email format.

`<input type="hidden" value="delhi">` Creates a hidden input field. This field is not visible to the user but its value is sent when the form is submitted.

`<input type= "number">` Creates an input field for entering a number.

`<input type="password">` Creates an input field for entering a password. The characters are masked for privacy.

`<input type="reset">` Creates a reset button that resets all form fields to their default values.

`<input type="time">` Creates an input field for selecting a time.

`<input type="url">` Creates an input field for entering a URL. It performs basic validation of the URL format.

`<input type="range" min="1000" max="5000">` Creates a slider control for selecting a value between the specified minimum and maximum values.

`<input type="button" onclick= "alert('ATISH IS HERE')" value="DANGER">`  Creates a button that does not submit the form. The onclick attribute defines a JavaScript function to be executed when the button is clicked.

`<input type="datetime-local" id="dtl" value="2022-02-28">` Creates an input field for selecting both date and time, with no time zone. The value attribute sets the initial date and time.

`<input type="month" name="MONTH">` Creates an input field for selecting a month and year.

`<input type="search" name="SEARCH">` Creates a search input field, optimized for search queries.

`<input type=" week" name="WEEK">` Creates an input field for selecting a week and year.

`<input type="tel" name="phone" pattern="[0-9]{10}">` Creates an input field for entering a telephone number. The pattern attribute specifies a regular expression for validation (in this case, a 10-digit number).

`<textarea cols="60" rows="10" ></textarea>`  tag creates a multi-line text input field where users can enter text. The cols attribute sets the width to 60 characters, and the rows attribute sets the height to 10 lines.

`<select>` Creates a drop-down list for selecting one or more options.

`<optgroup label="vehicle">` Groups related options within a `<select>` element and labels the group as "vehicle".

`<option value="one">car</option>` Defines an option within a drop-down list, with "car" as the visible text and "one" as the value.

`<input type="radio" name="gender" value="male" checked> MALE` Creates a radio button for selecting the "male" gender, initially checked.

`<input type="checkbox"> CSE` Creates a checkbox for selecting the "CSE" option.

`<datalist id="fruit">` Provides a list of pre-defined options for the associated input element.

`<option value="apple">` Defines an option in a <datalist> for the input element, with "apple" as the suggested value.

`<fieldset>` Groups related elements within a form, creating a box around them.

`<legend>BIO INFORMATION</legend>` Provides a caption for the content within a `<fieldset>`

## Input Attributes

`readonly` = no text change only rad.

`disabled` = disable the text.

`value` = gives a default value to your input min and max used for number, range, and date type.

`placeholder` = gives what to do with the input.

`required` = you have to fill in that input.

`step` = used in number and range type to give how many steps you want to jump.

`autofocus` = When you refresh your page it automatically focuses on that input type.

`autocomplete` = if you already fill up a format and you again try to fill it it gives you a hint.