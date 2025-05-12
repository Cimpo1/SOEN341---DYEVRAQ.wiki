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
ChatProps: selected chat and which user(ID) is using chat

### Methods
Chat: affects the chat area including text box and messages sending & display, also contains the chat with the AI chatbot, checks user permissions, message deletions

# ChatSidebar
* Imports UserSection, Conversation, Channel, UserStoredInDB, CreateConversation, UserIcon

### Interfaces
ChatSidebarProps: conversations, selected/not and session, users array, conversations arrays

### Methods
ChatSideBar: affects the area on the left listing conversations, chat creation buttons, AI chat listing

# CreateConversation
* Imports HoverState

### Interfaces
CreateConversationProps: users, session, button, group status

### Methods
NewConversation: handles conversation creation's features (who to add, who is admin if group)

# Footer

### Methods
Navbar: displays some copyrights

# HomeContent
* Imports ChatSidebar, Welcome, Chat, ChannelSidebar, User, Channel, Conversation

### Methods
HomeContent: Practically a big part of the chatting display page is assembled in here - getting & displaying & updating conversations

# Message
* Imports UserIcon, User

### Interfaces
MessageProps: content, user array, date & time, admin, deletion

### Methods
Message: the chat bubbles and the logic for deleting messages

# Navbar

### Methods
Navbar: home and logout buttons, also login and sign up buttons (with logic)

# UserIcon

### Interfaces
UserIconProps: image url, name, size?

### Methods
UserIcon: makes users have initials as profile icons

# UserSection
* Imports UserIcon, User

### Interfaces
UserSectionProps: conversation IDs, User array, selected chat

### Methods
* UserSection: displays users & groups pictures for sidebar chats
* getDisplayMembers: displays picture for group chats

# Welcome

### Methods
Welcome: Cute critter telling you to start chatting

