#Users(auth)
##Sign up
* As an unregistered and unauthorized I want to be able to sign up via a form
  * When on /signup
  * Entering an unregistered email, username and chosen password on a form should create an account and log me into that new user.
  * If invalid data is entered I should be informed what fields/what errors I need to fix in order to successfully create an account 

##Log in
* As an registered user, I want to be able to log into the website via a log in form
  * On /login, I would like to be able to enter my email and password
  * Upon form submission, I should be informed if my credentials are incorrect, if not I should be logged in and brought to my home view
##Logout 
* As a logged in user, I should be able to click my user profile icon in my nav bar and be provided an option to log out
* Upon log out I should be brought to the log in/sign up options page
##Demo
* As an unauthorized user, I should have an button on /signup, /login to allow me to visit the site as a guest without needing to sign up or log in:
##Update user profile/details
* As a logged in user, clicking on my user profile option should show me an option to edit my user profile
  * Edit Profile picture

##Chats
* As a registered & logged in user & member of a workspace, I should be able start a chat with another user in my DM List, a Chat is a private conversation between two users.
  * Other users in the workspace should be shown under the Chat tab on the left side nav bar
  * Clicking directly on the Chat menu tab should present me an option to search the workspace for a user.
     * Selecting a user should create a Chat with the selected user and me.
* When selecting a user that I have a pre-existing Chat with, it bring me to the existing Chat and present me with the most recent messages of our last conversation in that Chat.
    * When in a chat, I should be presented an input field at the bottom where I can write messages to the other user.
    * Scrolling up should load past messages of our conversation

#Channel/Chatroom/Group(not sure what ill call it yet
* as a registered & logged in user & member of a workspace, I should be able to view and join channels in the workspace
* as a member of a channel, I should be able to view messages of the channel
  * when selecting a channel, the most recent messages to the channel should be shown
  * when scrolling up in a channel, past channel chat history should be shown
* as a member of a channel, I should be able to send, edit and delete messages that I have sent to a channel

#Workspace
* A registered user should be able to create a new workspace
  * This will assign them the admin role for the workspace
  
* As admin of a workspace, I should be able to 




