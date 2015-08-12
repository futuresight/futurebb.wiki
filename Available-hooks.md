This is a list of hooks available for extension developers. See the [existing extensions](http://futurebb.futuresight.org/extensions) for examples. Also see [[Hook Formatting]] for details.

Please note that not all of these hooks are available in the current version of FutureBB (1.3), as many of them were implemented in the development builds.

## review_registration (1.3)
Reviews a registration (e.g. CAPTCHA processing). On an error, return false and add the appropriate message to $errors (which should be declared global for the function).
### Arguments
* username: the desired username
* password: the desired password
* email: the desired email

## show_captcha (1.3)
Show the CAPTCHA code at the bottom of the registration page. Takes no arguments.

## bbcode_toolbar (1.3)
Shows the HTML code for a BBCode toolbar between the subject and message boxes (or above the message box if posting a reply). Takes no arguments.

## bbcode_toolbar_bottom (1.4)
Shows the HTML code for a BBCode toolbar between the message box and the list of available features. Takes no arguments.

## new_topic (1.3)
Any code (e.g. subscriptions) that runs if a new topic is posted.
### Arguments
* subject: the subject
* message: the completely UNPARSED content of the posted message
* poster: the username of the user posting
* forum_url: the URL component of the current forum (e.g. "my-great-forum")
* topic_url: the URL component of the current topic (e.g. "futurebb-13-released-today")

## new_post (1.3)
Any code (e.g. subscriptions) that runs if a new post is created as a reply (this does not run if the above hook is run).
### Arguments
* id: the new post ID
* topic: the existing topic subject
* topic_url: the existing topic URL
* poster: the username of the user posting
* message: the completely UNPARSED content of the posted message
* forum_url: the URL component of the current forum
* forum: the name of the current forum

## load_header (1.3)
Put any additional stuff that needs to go under the "`<head>`" tag, such as styles or scripts. Takes no arguments.

## group_options_submit (1.4)
This runs in between generating $cfg_list and processing the submission for updating or creating user groups. Add additional options with $cfg_list as a global.
### Arguments
* new: true if creating a new group, false if updating an existing group

## group_options_bottom (1.4)
Runs after generating the last regular row in the table of options. Takes no arguments.

## user_promoted (1.4)
Runs when the user is promoted from one user group to another.