# 📝Overview
This system is designed to support a social and educational platform for young users, moderators, and administrators, with functionalities such as user interaction, chat, media sharing, reports, and admin moderation.


# 🏛️Architecture
![لقطة شاشة 2025-04-27 210615](https://github.com/user-attachments/assets/9c605f36-0fb9-4c11-a01b-051e2facfd3c)

## ‣ 🖥️Application Layer
The Application Layer represents the users and the means by which they interact with the system. It consists of guests, registered users, and administrators who access the platform through desktop and mobile browsers. This layer handles user actions such as browsing, posting, chatting, and managing content according to their roles, providing a secure, responsive, and user-friendly interface for seamless interaction.

## ‣ 🔧Service Layer (Backend Layer)
The Service Layer is in charge of carrying out the main tasks of the system and managing how the application works. It acts as a middleman between the Application Layer and the Data Layer. This layer processes and checks user actions, enforces access rules based on user roles (like student, moderator, or administrator), and makes sure all actions follow the platform's rules and policies.

It handles important tasks like logging in, managing profiles, creating and interacting with content (such as posts, comments, chats, voice calls, and video calls), handling reports, and performing admin tasks like moderating users and assigning roles. It also ensures data stays consistent, manages interactions between different parts of the system, triggers background tasks, and handles errors and logging.

## ‣ 🗄️Database Layer
The Database Layer, powered by Firebase, is responsible for storing and managing all application data, including user profiles, posts, chat messages, reports, and media files. It provides real-time synchronization and secure data access to support smooth interactions across the platform.

_________________________________________________________________________________________________________________________________________________________

# 🧩Database Design
![لقطة شاشة 2025-04-27 210635](https://github.com/user-attachments/assets/1b03c001-6277-4ff8-8400-ecc37ec94d0d)


# ➔ 👥Users Collection

## 🎯Purpose:
Stores all user profiles.

## 🧾Fields:

🔹 user_id (String) — Unique identifier for each user.

🔹 name (String) — User's full name (must be unique).

🔹 email (String) — User's email address.

🔹 role (String) — Role type (student, parent, guide, admin).

🔹 profile_image (String) — URL to the user's profile picture.

🔹 created_at (Timestamp) — Account creation date.

🔹 followers (Array of user_ids) — IDs of users following this user.

🔹 guide (String, optional) — Guide assigned to a user (if any).

🔹 parent (String, optional) — Parent assigned to a student (if any).

### 💡 This collection stores all the registered users of the platform, including their IDs, names, emails, roles, profile images, and creation timestamps. It serves as the foundation for user identity across the system.

_________________________________________________________________________________________________________________________________________________________

# ➔ 📸Posts Collection

## 🎯Purpose:
Stores posts created by users.

## 🧾Fields:

🔹 post_ID (String) — Unique identifier for the post.

🔹 user_Id (String) — ID of the user who created the post.

🔹 content (String) — Text content of the post.

🔹 media_Url (String, optional) — URL to attached media.

🔹 created_at (Timestamp) — Date and time the post was created.

🔹 likes (Array of user_Ids) — IDs of users who liked the post.

### 💡 This collection holds all user-created posts, containing text content, optional media, and associated likes and comments. It enables user-generated content sharing and interaction.

_________________________________________________________________________________________________________________________________________________________

# ➔ 💬Comments Collection (Subcollection under each Post)

## 🎯Purpose:
 Stores comments related to a specific post.

## 🧾Fields:

🔹 commentId (String) — Unique identifier for the comment.

🔹 text (String) — The content of the comment.

🔹 user_Id (String) — ID of the user who wrote the comment.

🔹 timestamp (Timestamp) — When the comment was created.

### 💡 This subcollection under each post stores individual comments, including the text, sender ID, and timestamp. It supports user interaction through post discussions.

_________________________________________________________________________________________________________________________________________________________

# ➔ 🗨️Chat Collection

## 🎯Purpose:
 Manages private or group chats between users.

## 🧾Fields:

🔹 participants (Array of user_Ids) — IDs of users in the chat.

🔹 type (String) — Chat type (Voice Call / Video / Messages).

🔹 createdAt (Timestamp) — When the chat started.

🔹 text (Array of Strings, optional) — Text messages if it’s a messaging chat.

### 💡 This collection manages private or group chats between users, recording participants and chat types. It facilitates real-time messaging and communication.

_________________________________________________________________________________________________________________________________________________________

# ➔ 📑Report Collection

## 🎯Purpose:
 Handles reports submitted by moderators.

## 🧾Fields:

🔹 report_Id (String) — Unique identifier for the report.

🔹 student_Id (String) — ID of the student being reported.

🔹 content (String) — Description of the report.

🔹 guide_Id (String) — ID of the guide submitting the report.

🔹 status (String) — Current status (open, under review, closed).

🔹 createdAt (Timestamp) — When the report was created.

### 💡 This collection records moderator's reports on their students, detailing the reported content, reporter, status, and timestamps.

_________________________________________________________________________________________________________________________________________________________










