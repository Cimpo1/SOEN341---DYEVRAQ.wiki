## Week 3
## Friday @ 4:30 (First real Meeting)

Sprint 1 due Feb 2
---
## Second meeting:
**Meeting Minutes**  
**Date:** Saturday, February 8th, 2025  
**Time:** 7:00 PM  

---
**Attendees:**  
- Ryo  
- Rita  
- David  
- Ella
- Quentin

---

**Decisions Made:**  

1. **User Authentication:**
   - We will use **Auth0** to store users' login information.
   - **Ryo** will be responsible for setting up and managing the Auth0 integration.

2. **Landing Page:**
   - **Rita** will be responsible for designing and developing the **landing page**, including the UI.

3. **Home Page:**
   - **David** will be responsible for creating the **home page**.
   - For now, the home page will only display login information.

4. **Weekly Meetings:**
   - Moving forward, our weekly meetings will include **sprint reviews** to assess progress and plan next steps.

---

**Action Items:**  

- **Ryo** to initiate the Auth0 setup.  
- **Rita** to begin work on the landing page and UI.  
- **David** to develop the basic structure of the home page with login functionality.  

Next meeting to be scheduled for **Sunday, February 16th, 2025 at 8pm**.  

**End of Meeting**  
---
## Meeting Minutes For the Week of March 3rd

### **Meeting 1**

**Date:** March 7, 2025\
**Time:** 12:45 PM\
**Attendees:** Vyktore, David, Quentin, Ya Yi, Ryo, Rita, Ella

#### **Agenda Items:**

- Block Diagram
- Key Features (3 main)
- Continuous Integration & Testing

#### **Discussion Points:**

- **Group Chat Feature**: The feature to be implemented was chosen.
- **Admin Roles**: Discussion on defining admin roles and their permissions.
- **Bug Fixes**: Identified issues that need to be addressed.
- **Refresh Rate**: Improving real-time updates for chat messages.
- **Task Assignments**: Distribution of front-end and back-end tasks.
- **Database & Frontend Communication**: Establishing the interface for data exchange.

#### **Additional Discussion:**

- **Adding People to a Chat**: How users will search for and add people.
- **Creating a New Group**: Functionalities related to group creation.

---

### **Meeting 2**

**Date:** March 9, 2025\
**Time:** 9:30 PM\
**Attendees:** David, Quentin, Ella, Ryo, Ya Yi

#### **Discussion Points:**

- **Sprint 3 Tasks**: Decisions made on the upcoming tasks for Sprint 3.
- **Database Updates**: Updates and changes required for the database.
- **Task Assignment**: Team members can self-assign tasks.
- **Team Updates**: The rest of the group was updated on the work that Ryo, Rita, Quentin, and Ya Yi had completed the previous day:
> - **User Information Handling**: Updated get/post methods to work with user objects, making it easier to display user information.
> - **Database Integration**: Need to add every Auth0 user to the database and create a user collection.
> - **Frontend Display**: User information should be displayed on the frontend and passed down through components.
> - **Automatic Message Updates**: Messages now refresh every 0.5 seconds without requiring manual refresh.
> - **Testing & Next Steps**: Testing available on the `userObject-#59` branch. Conversations need to be manually created via Postman for now. Next steps involve connecting the Auth0 database to MongoDB and implementing a "Create Conversation" feature to automate conversation creation.

**End of Meetings for March 3rd week**  
---
