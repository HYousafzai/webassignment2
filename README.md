# Student Event Registration Component

A standalone registration card for a fictional university event, built with HTML, Bootstrap 5, JavaScript and jQuery.

## Files
- index.html : the complete component (open this file in a browser)
- README.md : this file

## How to run
1. Unzip the folder.
2. Double-click index.html, or open it in any modern browser.
3. An internet connection is needed, because Bootstrap and jQuery load from a CDN.

## Features
### Component design
- Event title and description, name and email inputs, event dropdown (4 dummy events), Register button, message area.

### JavaScript
- Input validation: name and email must not be empty; email format is checked.
- Dynamic message: a personalised confirmation shows the student's name and chosen event.
- Style manipulation: "Toggle Theme" button switches the card between light and dark.

### jQuery
- Show/Hide: "Show Event Details" button with slideToggle().
- Effects: messages fade out and in with fadeOut()/fadeIn().
- Dynamic content: each registration is added to the list on screen.
- Event handling and selectors: mouseover/mouseout highlight on the event dropdown; clicking the card heading changes its colour.

## Testing checklist
- Submit with both fields empty: error shown.
- Submit with a name only: error names the email field.
- Submit with an invalid email: email error shown.
- Submit with valid details and no event selected: warning shown.
- Submit valid details with an event: personalised message and list entry appear.
- Click Show/Hide Event Details, Toggle Theme, and the card heading.
- Hover over the event dropdown.
