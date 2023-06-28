## Landing View

* Returns the landing page. This page will allows users to:
    * Access the sign in/sign up view

        * `/`

## Sign In View

* Renders the sign in page
    * Allows the user to sign into their account

        * `/sign-in`

## Sign Up View

* Renders the sign up page
    * Allows the user to create an account

        * `/sign-up`

## Create Team View

* Renders the create team page
    * Allows users to create a team

        * `/new-team`

## Teams View

* Renders a page that contains a list of joined teams or available Teams to join. This page allows users to:
    * Select a Team to view

        * `/teams`

## Channel View

* Renders a page that contains list of messages for the specified channel in the specified team. This page allows users to:
    * View all messages
    * Create a new message
    * Update any messages created by the user
    * Delete any message created by the user

        * `/teams/:teamId/channels/:channelId`

## Direct Message View

* Renders a page the contains the list of messages between the user and the specified recipient. This page allows users to:
    * View all messages between both user and recipient
    * Create a new message
    * Update any messages created by the user
    * Delete any message created by the user

        * `/direct-messages/:recipientId`

## New Message View

* Renders a page that allows the user to create a new direct message. This page allows users to:
    * View a list of all members available in the Team
    * Select a member to send a message to
    * Create a new message to initiate a direct message

        * `/new-message`

## Replies View

* Renders a sidebar that contains a list of messages/replies to the specified message. This page allows users to:
    * View all replies to a message
    * Create a reply to message
    * Update a reply made to a message
    * Delete a reply made to a message

        * `/replies/:replyId`