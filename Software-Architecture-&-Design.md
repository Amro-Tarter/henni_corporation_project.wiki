# Overview
This system is designed to support a social and educational platform for young users, moderators, and administrators, with functionalities such as user interaction, chat, media sharing, reports, and admin moderation.


# Architecture
![لقطة شاشة 2025-04-27 094820](https://github.com/user-attachments/assets/14b24b80-8a42-4e87-86e3-6dcd7e84a0b4)

## ‣ Client Layer
The Client Layer consists of the different types of users interacting with the system, including guests, registered users, and administrators. Users access the platform through their devices, initiating actions such as browsing, posting, chatting, or managing content based on their assigned roles.

## ‣ Access Layer
The Access Layer provides the technological medium through which users interact with the system, primarily using desktop and mobile browsers. This layer ensures users can securely access services and features through a responsive and user-friendly interface.

## ‣ Service Layer
The Service Layer handles the core business logic of the system. It processes user actions according to defined workflows such as managing profiles, posts, chats, reports, and administrative tasks like user moderation and content management, ensuring that operations are executed correctly and efficiently.

## ‣ Database Layer
The Database Layer, powered by Firebase, is responsible for storing and managing all application data, including user profiles, posts, chat messages, reports, and media files. It provides real-time synchronization and secure data access to support smooth interactions across the platform.

# Database Design
![لقطة شاشة 2025-04-27 093114](https://github.com/user-attachments/assets/9296cc2b-fa5f-4a4c-81bc-28cba75548b8)

## ‣ Users Collection
The Users collection stores information about each registered user on the platform. Each document represents a user and contains attributes such as user ID, name, email, role, profile image URL, and the creation timestamp. This collection serves as the central reference point for user identity across the system.

## ‣ Posts Collection
The Posts collection holds the content created by users. Each post document includes the post ID, the ID of the user who authored it, the post’s textual content, an optional media URL, a creation timestamp, and lists of likes and comments. This collection supports user-generated content sharing and engagement.

## ‣ Chat Collection
The Chat collection manages private chat sessions between users. Each chat document records the IDs of the participant users and the type of chat (e.g., private). It acts as a container for associated messages and enables real-time text communication.

## ‣ Message Collection
The Message collection is a subcollection under each chat. It stores individual text messages sent during conversations, with each document containing a message ID, the sender’s user ID, the message text, and a timestamp. This structure supports efficient real-time messaging between users.

## ‣ Report Collection
The Report collection records instances of user-reported content or behavior. Each report document includes a unique report ID, the ID of the user being reported, the report’s content description, the ID of the user who submitted the report, the current status (e.g., open, closed), and the timestamp of creation. It supports moderation and administrative review workflows.

## ‣ Role Collection
The Role collection stores the role assignment for users. Each document links a user ID to a role type, such as 'student', 'moderator', 'admin', or 'manager'. This separation allows flexible role management and helps control access permissions across different parts of the platform.







