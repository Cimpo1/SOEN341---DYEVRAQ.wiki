_Disclaimer: lots of code, lots of headache, here's a summary_

# ChannelSidebar
* Imports Channel

### Interfaces
ChannelSidebarProps: information of the channel, selection, and user status

### Methods
ChannelSideBar: controls channel creation, visibility and other status

# Chat
* Imports Message, MessageComponent, Conversation, UserIcon

### Interfaces
* ChatProps: selected chat and which user(ID) is using chat
* Channel: ID, name, and messages in an array

### Methods
Chat: affects the chat area including text box and messages display, also contains the chat with the AI chatbot

# ChatSidebar
* Imports UserSection, Conversation, Channel, CreateConversation, UserIcon

### Interfaces
* UserStoredInDB: information of user from the database
* ChatSidebarProps: conversations, selected/not and session

### Methods
ChatSideBar: affects the area on the left listing conversations, chat creation buttons, AI chat

# Footer

### Methods
Navbar: displays some copyrights

# HomeContent
* Imports ChatSidebar, Welcome, Chat, ChannelSidebar

### Interfaces
* User: to display name and image
* Channel: ID, name, and messages in an array
* Conversation: a lot of arrays to properly display conversations

### Methods
HomeContent: Practically a big part of the chatting display page is assembled in here

# Message
* Imports UserIcon, User

### Interfaces
* Message: senderId, id (message itself), content
* MessageProps: content, user array, date & time, admin

### Methods
Message: the chat bubbles and the logic for deleting messages

# Navbar

### Methods
Navbar: home and logout buttons, also login and sign up buttons (with logic)

# UserIcon

### Interfaces
* UserIconProps: image url, name, size?

### Methods
UserIcon: makes users have images as profile icons

# UserSection
* Imports UserIcon, User

### Interfaces
* UserSectionProps: conversation IDs, User array, selected chat

### Methods
* UserSection: displays users and profile pictures from sidebar chat?
* getDisplayMembers: displays picture for group chats

# Welcome

### Methods
Welcome: Cute critter telling you to start chatting

