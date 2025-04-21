# Use Case 1: User Search
● Name: Search for Users

● Brief Description: Users can search for other users by name

● Actors: All registered users.

● Preconditions: User must be logged in.

● Basic Flow:

○ User enters a search query.

○ System retrieves and displays matching users.

○ User selects a profile to view.

● Alternate Flows:

○ No results found -> Show appropriate message.

● Exception Flows: None.

● Post Conditions:

○ User finds relevant profiles.
# Use Case 2: Follow/Unfollow Users

● Name: Follow/Unfollow Users

● Brief Description: Users can follow or unfollow others to see their updates.

● Actors: All registered users.

● Preconditions: User must be logged in.

● Basic Flow:

○ User searches for another user.

○ User clicks "Follow" button.

○ System updates the user’s following list.

● Alternate Flows:

○ User clicks "Unfollow" to remove someone from their following list.

● Exception Flows:

○ Network issue -> Show error message.

● Post Conditions:

○ User successfully follows/unfollows another user.

# Use Case 3: Like & Comment on Posts

● Name: Like & Comment on Posts

● Brief Description: Users can like and comment on posts to engage with shared

content.

● Actors: All registered users.

● Preconditions: User must be logged in.

● Basic Flow:

○ User views a post.

○ User clicks "Like" or enters a comment.

○ System records the interaction.

● Alternate Flows:

○ User removes a like or deletes a comment.

● Exception Flows:

○ Network issue -> Show error message.

● Post Conditions:

○ Engagement is updated on the post.

# Use Case 4: Chat Management by Admins

● Name: Manage User Chats

● Brief Description: Administrators can monitor and manage user chats.

● Actors: Administrators.

● Preconditions: Admin must be logged in.

● Basic Flow:

○ Admin navigates to the chat management panel.

○ Admin reviews user messages.

○ Admin takes appropriate action (warn, mute, or remove a user if necessary).

● Alternate Flows: None.

● Exception Flows:

○ System error prevents chat retrieval -> Show error message.

● Post Conditions:

○ Admin successfully manages user chats.

# Use Case 5: Remove Inappropriate Chats

● Name: Remove Inappropriate Chats

● Brief Description: Administrators can remove messages that violate community

guidelines.

● Actors: Administrators.

● Preconditions: Admin must be logged in.

● Basic Flow:

○ Admin identifies inappropriate messages.

○ Admin selects messages for removal.

○ System removes the messages and logs the action.

● Alternate Flows:

○ Admin reports a user instead of deleting messages.

● Exception Flows:

○ Message removal fails -> Show error message.

● Post Conditions:

○ Inappropriate messages are deleted from the system.

# Use Case 6: Deactivate Accounts

Name: Deactivate Accounts

Brief Description: The system administrator can deactivate user accounts when necessary.

Actors: System Administrator

Preconditions: The administrator must be logged in.

Basic Flow:

1. Admin navigates to the user management panel.

2. Admin selects a user account.

3. Admin clicks "Deactivate."

4. System updates the account status to inactive.

Alternate Flows:

● Admin cancels the deactivation -> No changes are made.

Exception Flows:

● System error prevents deactivation -> Show error message.

Post Conditions:

● User account is deactivated and cannot be accessed.

# Use Case 7: Reset Passwords

Name: Reset Passwords

Brief Description: The administrator can reset a user’s password upon request.

Actors: System Administrator

Preconditions: Admin must be logged in.

Basic Flow:

1. Admin navigates to the password reset section.

2. Admin selects a user and initiates a reset.

3. System generates a new password or sends a reset link.

4. User receives an email with reset instructions.

Alternate Flows:

● User already reset their password recently -> Show notification.

Exception Flows:

● Email delivery fails -> Show an error message.

Post Conditions:

● User receives a reset password or reset link successfully.

# Use Case 8: Manage Reports

Name: Manage Reports

Brief Description: The administrator can review and take action on reported content.

Actors: System Administrator

Preconditions: Admin must be logged in.

Basic Flow:

1. Admin accesses the report management panel.

2. Admin reviews reports on inappropriate content.

3. Admin takes action (warn, remove content, ban user).

4. System updates the report status.

Alternate Flows:

● Admin marks the report as invalid and takes no action.

Exception Flows:

● System error prevents report access -> Show an error message.

Post Conditions:

● Reports are processed, and necessary actions are taken.

# Use Case 9: Manage User Profile Details

Name: Manage User Profile Details

Brief Description: Admin can update user profile information if necessary.

Actors: System Administrator

Preconditions: Admin must be logged in.

Basic Flow:

1. Admin navigates to the user management panel.

2. Admin selects a user profile.

3. Admin edits profile details.

4. System saves and updates the profile.

Alternate Flows:

● Admin cancels changes -> No modifications are made.

Exception Flows:

● System error prevents updates -> Show error message.

Post Conditions:

● User profile details are updated successfully.

# Use Case 10: Specify User Role

Name: Specify User Role

Brief Description: Admin assigns roles (mentor, manager, user, etc.) to registered users.

Actors: System Administrator

Preconditions: Admin must be logged in.

Basic Flow:

1. Admin accesses the role assignment section.

2. Admin selects a user and assigns a role.

3. System updates the user's role permissions.

Alternate Flows:

● Admin removes a role instead of assigning a new one.

Exception Flows:

● System error prevents role assignment -> Show error message.

Post Conditions:

● User role is updated in the system.

# Use Case 11: Update Profile Picture

● Name: Update Profile Picture

● Brief Description: Users can update their profile picture.

● Actors: Registered users.

● Preconditions:

○ User must be logged in.

○ User must have an existing profile.

● Basic Flow:

○ User navigates to the profile settings page.

○ User selects the option to update the profile picture.

○ System prompts the user to upload a new image.

○ User selects an image file and confirms the update.

○ System updates the profile picture and displays the new image.

● Alternate Flows:

○ User uploads a file that is not an image -> Display an error message.

○ User uploads a file that exceeds the size limit -> Notify the user to upload a
smaller file.

● Exception Flows:

○ System error occurs during the upload -> Display an error message and
request a retry.

● Postconditions:

○ Profile picture is updated successfully.

# Use Case 12: Add Posts

● Name: Add Posts

● Brief Description: Users can add new posts to share content.

● Actors: Registered users.

● Preconditions:

○ User must be logged in.

○ User must have an active profile.

● Basic Flow:

○ User navigates to the post creation page.

○ User enters the content (text, image, video).

○ User clicks on the "Post" button.

○ System saves the post and displays it on the user's profile.

● Alternate Flows:

○ User uploads an unsupported file format -> Display an error message.

○ User leaves the page before submitting -> Prompt a confirmation to discard or
save the draft.

● Exception Flows:

○ System error occurs during submission -> Display an error message.

● Postconditions:

○ The post is successfully added to the user's profile.

# Use Case 13: Create Reports

● Name: Create Reports

● Brief Description: Moderators create reports detailing the activities and hours they

spent with the children.

● Actors: Moderators(user).

● Preconditions:

○ Moderator must be logged in.

○ Moderator must have reporting permissions.

● Basic Flow:

○ Moderator navigates to the reports section.

○ Moderator selects the option to create a new report.

○ System displays a form for entering report details.

○ Moderator fills in the report, including:

■ Activities performed.

■ Hours spent with children.

■ Observations or notes.

○ Moderator submits the report.

○ System saves the report and notifies the administration.

● Alternate Flows:

○ Moderator leaves the page before submitting -> Prompt to save as a draft.

○ Moderator forgets to fill in required fields -> System prompts to complete
missing details.

● Exception Flows:

○ System error occurs during submission -> Display an error message and
allow retry.

● Postconditions:

○ The report is successfully saved and available for review by administrators.

# Use Case 14: Login
● Name: Login

● Brief Description: Users must choose their role (Student, Moderator, Manager)
when accessing the login page. If they are registered, they can log in; otherwise, they
must complete the registration process first.

● Actors: Registered users.

● Preconditions:

○ The user must have access to the login page.

○ The user must have an existing account.

● Basic Flow:

○ User navigates to the login page.

○ User selects their role (Student, Moderator, Manager).

○ System displays the corresponding login form.

○ User enters their credentials (username and password).

○ System verifies the credentials.

○ If the credentials are valid, the user is redirected to their profile.

● Alternate Flows:

○ Incorrect login credentials:

■ System displays an error message and prompts the user to retry.

○ User does not select a role:

■ System prompts the user to select a role before proceeding.

● Exception Flows:

○ System error occurs during login:

■ Display an error message and allow retry.

● Postconditions:

○ If login is successful, the user gains access to their profile.

# Use Case 15: Register

● Name: Register.

● Brief Description: Users who are not registered must complete the registration
process before logging in.

● Actors: Unregistered users.

● Preconditions:

○ The user must have access to the registration page.

● Basic Flow:

○ User selects "Register" option from the login page.

○ System displays the registration form.

○ User fills in the required details and submits the form.

○ System creates an account for the user.

○ System redirects the user to the login page.

● Alternate Flows:

○ User leaves the page before completing registration:

■ System discards the entered information.

○ User enters invalid or incomplete data:

■ System displays an error message and prompts the user to correct the
errors.

● Exception Flows:

○ System error occurs during registration:

■ Display an error message and allow retry.

# Use Case 16: Communication

● Name: Communication.

● Brief Description: Users can communicate with each other through different
methods, including chat, voice calls, and video calls. Students can communicate with
other students or their assigned moderators.

● Actors: Registered users (Students, Moderators).

● Preconditions:

○ The user must be logged in.

● Basic Flow:

○ User navigates to the communication section.

○ User selects a communication method (Chat, Voice Call, Video Call).

○ System initiates the selected communication mode.

○ System sends a notification to the recipient’s device informing them of the
incoming message or call.

○ Users can exchange messages or engage in a call.

● Alternate Flows:

○ User selects an unavailable communication method:

■ System notifies the user and prevents access.

● Exception Flows:

○ System error occurs during communication:

■ Display an error message and allow retry.

● Postconditions:

○ Communication session is established.

# Use Case 17: Chat

● Name: Chat

● Brief Description: Users can send and receive text messages in real-time. Students
can communicate with other students or their assigned moderators.

● Actors: Registered users (Students, Moderators).

● Preconditions:

○ The user must be logged in.

● Basic Flow:

○ User selects a contact (another student or their moderator).

○ System displays the chat interface.

○ User types and sends messages.

○ System delivers messages in real-time.


○ System sends a notification to the recipient’s device indicating a new
message has been received.

● Alternate Flows:

○ If the recipient is offline:

■ System stores the message and delivers it when the recipient is
online.

● Exception Flows:

○ System error occurs while sending a message:

■ Display an error message and allow retry.

● Postconditions:

○ Messages are sent and received successfully.

# Use Case 18: Voice Call

● Name: Voice Call

● Brief Description: Users can engage in real-time voice communication.

● Actors: Registered users (Students, Moderators).

● Preconditions:

○ The user must be logged in.

○ The recipient must be online.

● Basic Flow:

○ User selects a contact (another student or their moderator).

○ User selects the voice call option.

○ System sends a notification to the recipient’s device about the incoming call.

○ System establishes a voice connection.

○ Users engage in a voice conversation.

● Alternate Flows:

○ If the recipient does not answer:

■ System notifies the caller and ends the call.

● Exception Flows:

○ System error occurs during the call:

■ Display an error message and allow retry.

● Postconditions:

○ Voice call is completed successfully.

# Use Case 19: Video Call

● Name: Video Call

● Brief Description: Users can engage in real-time video communication. Students
can communicate with other students or their assigned moderators.

● Actors: Registered users (Students, Moderators).

● Preconditions:

○ The user must be logged in.

○ The recipient must be online.

○ Users must have a working camera and microphone.

● Basic Flow:

○ User selects a contact (another student or their moderator).

○ User selects the video call option.

○ System sends a notification to the recipient’s device about the incoming video
call.

○ System establishes a video connection.

○ Users engage in a video conversation.

● Alternate Flows:

○ If the recipient does not answer:

■ System notifies the caller and ends the call.

○ If the camera or microphone is not working:

■ System displays an error message and suggests troubleshooting
steps.

● Exception Flows:

○ System error occurs during the call:

■ Display an error message and allow retry.

● Postconditions:

○ Video call is completed successfully.

# Use Case 20: Content Moderation and Management

● Name: Content Moderation and Management.

● Brief Description: The system administrator can manage and moderate content on
the website, including updating news, events, and images.

● Actors: System Administrator.

● Preconditions:

○ The administrator must be logged in.

● Basic Flow:

○ Administrator navigates to the content management section.

○ Administrator selects the type of content to modify (news, events, images,
etc.).

○ Administrator edits, adds, or removes content.
○ System updates the website with the changes.

● Alternate Flows:
○ If content modification is invalid:
■ System prompts the administrator to correct it.

● Exception Flows:
○ System error occurs during content update:

■ Display an error message and allow retry.

● Postconditions:

○ Website content is successfully updated.

# Use Case 21: Modify Content

● Name: Modify Content.

● Brief Description: The system administrator can modify existing content on the
website, including editing news articles, updating event details, and replacing
images.

● Actors: System Administrator.

● Preconditions:

○ The administrator must be logged in.

● Basic Flow:

○ Administrator selects content to modify.

○ Administrator makes necessary changes.

○ System saves the updates and applies them to the website.

● Alternate Flows:

○ If content modification is invalid:

■ System prompts the administrator to correct it.

● Exception Flows:

○ System error occurs during modification:

■ Display an error message and allow retry.

● Postconditions: The modified content is successfully saved and updated on the
website.

[Use Case Templates.pdf](https://github.com/user-attachments/files/18815854/Use.Case.Templates.pdf)