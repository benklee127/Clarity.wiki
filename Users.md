# Users(auth)
## Sign up
* As an unregistered and unauthorized I want to be able to sign up via a form
  * When on /signup
  * Entering an unregistered email, username and chosen password on a form should create an account and log me into that new user.
  * If invalid data is entered I should be informed what fields/what errors I need to fix in order to successfully create an account 

## Log in
* As an registered user, I want to be able to log into the website via a log in form
  * On /login, I would like to be able to enter my email and password
  * Upon form submission, I should be informed if my credentials are incorrect, if not I should be logged in and brought to my home view
## Logout 
* As a logged in user, I should be able to click my user profile icon in my nav bar and be provided an option to log out
* Upon log out I should be brought to the log in/sign up options page
## Demo
* As an unauthorized user, I should have an button on /signup, /login to allow me to visit the site as a guest without needing to sign up or log in:
##Update user profile/details
* As a logged in user, clicking on my user profile option should show me an option to edit my user profile
  * Edit Profile picture

# Messages
* As a registered & logged in user & member of a workspace, I should be able to create/send messages to channels in workspace that I am a part of 
* As a member of a workspace I should be able to see messages to other members of the workspace and to channels in the workspace that I am a part of
*  as a logged in user I should be able to update and delete my own messages


# Channel/Chatrooms
* as a registered logged in user I should be able to create channels in my workspace
* as a registered & logged in user & member of a workspace, I should be able to view and join channels in the workspace
* as a member of a channel, I should be able to view messages of the channel
  * when selecting a channel, the most recent messages to the channel should be shown
  * when scrolling up in a channel, past channel chat history should be shown
* as a member of a channel, I should be able to send, edit and delete messages that I have sent to a channel
* as creator of a channel or admin of the workspace I should be able to edit it's title, description and icon, I should also have the option to delete the channel



# Workspace
* A registered user should be able to create a new workspace
  * This will assign them the admin role for the workspace
* As admin of a workspace, I should be able to change the workspace's profile and settings
  * Edit the title, icon and privacy settings of the workspace
* As admin of a workspace I should be to create channels for my workspace
* As admin of a workspace I should be able to assign the admin/moderator role to others in the workspace




