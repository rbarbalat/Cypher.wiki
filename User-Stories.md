# User Stories
​
## Users
​
### Sign Up
​
* As a new user, I want to be able to sign up for the Cypher application via a sign-up form.
  * When I access the `/signup` page:
    * I should see a clear and intuitive form where I can enter my email, username, and preferred password.
    * The application should automatically log me in upon successful completion of the sign-up form, granting me access to all the functionalities available.
    * If I enter invalid data on the sign-up form:
      * The application should display error messages indicating the failed validations.
      * The form should repopulate with my valid entries (except the password).
      * This allows me to correct the errors without needing to re-enter the valid data.
​
​
### Log in
​
* As a registered user, I want to be able to log in to the Cypher application via a log-in form.
  * When I navigate to the `/login` page:
    * There should be a well-designed form where I can enter my email and password.
    * Upon successful completion of the log-in form, the application should log me in, granting me access to the full range of features.
    * If I enter invalid data on the log-in form:
    * The application should inform me about the failed validations.
      * The form should repopulate with my valid entries (except the password).
      * This allows me to correct any mistakes without needing to re-enter the valid information.
​
### Demo User
​
* As a new or unregistered user, I want to have the option to access the Cypher application as a guest without signing up or logging in.
  * When I visit either the `/signup` or `/login` pages:
    * There should be a clearly visible and easily accessible "Demo User" button.
    * Clicking on the "Demo User" button should log me in and grant me access to the application's features and functionalities.
    * This allows me to explore and test the site without the need for credentials.
​
### Log Out
​
* As a logged-in user, I want to be able to log out from the Cypher application easily.
  * On any page of the site:
    * There should be a prominently displayed log-out button in the navigation bar.
    * Clicking on the log-out button should immediately log me out of my account.
    * I should be redirected to a page displaying recent activity or a sign-in page.
    * This feature ensures that I can easily log out and maintain the security of my information.
​
### Joining Teams
    * As a user, I can request to join an existing team.
    * Upon approval of my request I have access to all the public channels of the team.

### Creating Teams
    * As a user, I can create a Team, add a team image.
    * I have administrative rights over my Team.


### Create Channels
​
* As a team admin, I want to be able to create new channels in the Cypher application.
  * When I am logged in:
    * There should be an option to create a new channel.
      * Upon selecting the option, I should be presented with a form where I can enter the channel name, description, and choose its privacy settings (private or public).
      * After submitting the form, the new channel should be created and accessible to the selected team members.
      * After successfully creating a channel the user should be redirected to the new Channel page.
​
### Joining Channels
​
* As a team member, I want to be able to join existing channels in the Cypher application.
  * When I navigate to the channel list
    * I should see a list of available channels.
    * I can select a channel and request to join it.
    * Once my request is approved by the channel admin or owner:
      * I should be added as a member of the channel.
      * I should gain access to its conversations, resources and be able to participate.
​
### Sending Direct Messages
​
* As a Cypher user, I want to be able to send direct messages to other users.
  * When I am logged in:
      * I should have a direct message feature available.
      * I can select a user from my contacts or search for their username/email.
      * I can initiate a direct message conversation with them.
      * I can send messages back and forth, enabling seamless communication between individuals.
      * History of direct messages persists across logins.
      * I can delete direct messages that I sent previously.

### Deleting Teams
    * The team creator can delete his team and all associated channels by clicking a delete button when logged in after confirming his selection.

### Deleting Channels
    * The team admins can delete a channel and all associated live chats.

### Channel Live Chats
    * All logged in users can participate in live chats which are visible to all channel members
    * Messages are displayed in chronological order 
    * Users can update and/or delete their live chats
    * The user who posted the chat has his name displayed next to the message.



