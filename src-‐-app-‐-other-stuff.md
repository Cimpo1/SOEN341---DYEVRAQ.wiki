# api
Each route.ts file is in a folder with the name of the role it handles so please refer to the folder names to know. Example, AIChatBot's route.ts handles the Cohere AI POSTing and response generation, while allUsers's route.ts handles GETting user arrays

# Styles grouping
Each styling document follows one of the naming convention:
* stylesComponent.tsx
* Component.module.css
* Component.css
Please refer to the names to know which component it is styling

# Interfaces grouping
#### A few frequently used interfaces were grouped in the same area for cleaner export. Descriptions attempts moved here

## User
Name and image
## Channel
ID, name, and messages in an array
## Conversation
A lot of arrays to properly display conversations
## Message
SenderId, id (message itself), content
## UserStoredInDB
Information of user from the database
## HoverState
Change admin rights/no admin rights colors