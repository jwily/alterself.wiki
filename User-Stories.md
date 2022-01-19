## Authentication
_As a new user, I want to sign in so that I might access the site's features_
* The sign up form can be accessed by either a sign up button in the nav bar
* The sign up form prompts user to input first name, last name, username, email address, password, and confirm password
* Errors due to invalid or missing inputs are displayed to the right of the sign up form upon clicking submit
* Upon successful submit, users are redirected to the home page

_As a registered user, I want to sign in so that I might access the site's features_
* The login button in the nav bar will redirect users to the login form
* The login form prompts users to enter either their email address or username and their password
* Invalid login attempts will alert users that login failed with the given credentials
* Upon successful login, users are redirected to the home page

_As a logged in user, I want to log out so that I might ensure the security of my information on shared machines_
* Upon clicking the log out button in the nav bar, users are signed out and redirected to the home page
* The home page will no longer display the campaign and roster links, but rather the introductory splash page

## Characters
_As a logged in user, I want to view all of my created characters so that I can easily navigate to any individual character_
* Upon navigating to the characters roster page, users will be greeted by a grid of character icons featuring either the character's user-assigned image or the first letter of the character's name
* Upon clicking a character's icon, users will be redirected to the individual character's character sheet
* Characters will by default be sorted by when they were last updated

_As a logged in user, I want to be able to create a character so that I might engage in a new individual storyline_
* Upon clicking the create new character button on the roster page, a modal form will prompt users to enter the character's name, race, class, and background, along with the option to upload an image that will serve as the character's icon with guidelines provided as to the nature of ideal image parameters

_As a logged in user, I want to be able to edit the various fields within a character's sheet to accurately reflect the changes the character is experiencing in a session of Dungeons and Dragons_
* Any changes made to the various input fields the reflect a character's information will automatically save that information
* Certain attributes, such as primary ability scores, will automatically update related input-disabled fields on the character sheet
* Selecting certain input fields will subtly highlight related information on the character page

_As a logged in sure, I want to delete a character should I no longer wish to play with that character_
* Delete buttons are available to the user both on the character roster grid and on individual character pages
* Upon clicking delete, a modal will display prompting users to enter the name of their character to confirm deletion
* Upon deletion, users are redirected to their roster

## Features and Traits
_As a logged in user viewing a character sheet, I want to be able to view the details of a feature or trait to remind myself of that feature or trait's functionality_
* By default, features and traits will be sorted alphabetically within the features and traits pane
* By default, features and traits will be displayed by name only, truncated with ellipses should the name be particularly long
* Upon clicking a feature or trait's name, the feature or trait will expand to display its description
* Clicking upon the feature or trait's name once more will close the description

_As a logged in user viewing a character sheet, I want to be able to add features and traits to the character to accurately reflect the character's capabilities given their lifespan in a campaign_
* A plus icon button, when clicked, will open up a form that prompts users to input a name and description for a feature or trait
* Upon clicking the add button or pressing Return on the keyboard, the new feature or trait will be added to a character's list of features and traits
* If a name was not given, an error message will render prompting users to input a name

_As a logged in user viewing a character sheet, I want to be able to edit a feature or trait to accurately reflect the character's capabilities given their lifespan in a campaign_
* Each feature or trait will have an associated edit icon next to their name
* When the edit icon is clicked, a form identical to that of the creation process will render
* The form is submitted in the same manner as that of the creation process

_As a logged in user viewing a character sheet, I want to be able to delete a feature or trait to accurately reflect the character's capabilities given their lifespan in a campaign_
* Each feature or trait will have an associated delete icon next to their name
* When the delete icon is clicked, a prompt will render at the top of the feature and list pane asking users to confirm deletion
* Upon confirmation of deletion, the feature or trait will be removed from the character sheet