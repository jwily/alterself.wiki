## Authentication
*** As a new user, I want to sign in so that I might access the site's features ***
* The sign up form can be accessed by either a sign up button in the nav bar
* The sign up form prompts user to input first name, last name, username, email address, password, and confirm password
* Errors due to invalid or missing inputs are displayed to the right of the sign up form upon clicking submit
* Upon successful submit, users are redirected to the home page

*** As a registered user, I want to sign in so that I might access the site's features ***
* The login button in the nav bar will redirect users to the login form
* The login form prompts users to enter either their email address or username and their password
* Invalid login attempts will alert users that login failed with the given credentials
* Upon successful login, users are redirected to the home page

*** As a logged in user, I want to log out so that I might ensure the security of my information on shared machines ***
* Upon clicking the log out button in the nav bar, users are signed out and redirected to the home page
* The home page will no longer display the campaign and roster links, but rather the introductory splash page

## Characters
*** As a logged in user, I want to view all of my created characters so that I can easily navigate to any individual character ***
* Upon navigating to the characters roster page, users will be greeted by a grid of character icons featuring either the character's user-assigned image or the first letter of the character's name
* Upon clicking a character's icon, users will be redirected to the individual character's character sheet
* Characters will by default be sorted by when they were last updated

*** As a logged in user, I want to be able to create a character so that I might engage in a new individual storyline ***
* Upon clicking the create new character button on the roster page, a modal form will prompt users to enter the character's name, race, class, and background, along with the option to upload an image that will serve as the character's icon with guidelines provided as to the nature of ideal image parameters

*** As a logged in user, I want to be able to edit the various fields within a character's sheet to accurately reflect the changes the character is experiencing in a session of Dungeons and Dragons ***
* Any changes made to the various input fields the reflect a character's information will automatically save that information
* Certain attributes, such as primary ability scores, will automatically update related input-disabled fields on the character sheet
* Selecting certain input fields will subtly highlight related information on the character page

*** As a logged in sure, I want to delete a character should I no longer wish to play with that character ***
* Delete buttons are available to the user both on the character roster grid and on individual character pages
* Upon clicking delete, a modal will display prompting users to enter the name of their character to confirm deletion
* Upon deletion, users are redirected to their roster