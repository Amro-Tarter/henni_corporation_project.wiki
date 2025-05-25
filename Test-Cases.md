# 🧪 Test Cases Documentation
Comprehensive test execution results and analysis

## ✅ Summary
- **Total Tests:** 10
- ✅ **Passed:** 9
- ❌ **Failed:** 1
- 📈 **Success Rate:** 90%

---

## 📋 Test Case 1: Create New Project

| Field              | Value |
|--------------------|-------|
| **Test ID**        | 1 |
| **Description**    | Create New Project |
| **Pre-condition**  | Admin is signed-in |
| **Test Steps**     | 1. Scroll to projects section on public page<br>2. Click `צפו בכל הפרויקטים שלנו`<br>3. Choose `פרויקטי אדמה`<br>4. Click `הוסף פרויקט חדש`<br>5. Fill form<br>6. Click `הוסף פרויקט` |
| **Test Data**      | Title: "בנייה מאדמה"<br>Location: "Jaffa"<br>Date: "10/06/2025"<br>Photo: ""<br>Description: "Plan plants with team" |
| **Expected Result**| Project saved in Firestore, appears in projects list |
| **Actual Result**  | Project saved in Firestore, appears in project list |
| **Status**         | ✅ Pass |

---

## 📋 Test Case 2: Subscribe to Newsletter

| Field              | Value |
|--------------------|-------|
| **Test ID**        | 2 |
| **Description**    | Subscribe to Newsletter |
| **Pre-condition**  | - |
| **Test Steps**     | 1. Click `אודות העמותה`<br>2. Click `הרשמו לניזלטר`<br>3. Enter email<br>4. Click `הירשם` |
| **Test Data**      | "laith" |
| **Expected Result**| Validation message: “Please include an '@' in the email address.” |
| **Actual Result**  | Validation message displayed |
| **Status**         | ✅ Pass |

---

## 📋 Test Case 3: Add Comment to a Post

| Field              | Value |
|--------------------|-------|
| **Test ID**        | 3 |
| **Description**    | Add Comment to a Post |
| **Pre-condition**  | User is registered |
| **Test Steps**     | 1. Locate post<br>2. Click input `הוסף תגובה...`<br>3. Type long comment<br>4. Click send |
| **Test Data**      | "a" repeated 500 times |
| **Expected Result**| Comment wraps and appears under post |
| **Actual Result**  | Text overflowed without wrapping |
| **Status**         | ❌ Failed |
| **Notes**          | No max-length enforcement shown |

---

## 📋 Test Case 4: Upload Profile Picture

| Field              | Value |
|--------------------|-------|
| **Test ID**        | 4 |
| **Description**    | Upload Profile Picture |
| **Pre-condition**  | User is logged in |
| **Test Steps**     | 1. Open profile<br>2. Click profile picture<br>3. Upload image |
| **Test Data**      | Random photo |
| **Expected Result**| Profile picture is updated |
| **Actual Result**  | Profile picture changed successfully |
| **Status**         | ✅ Pass |

---

## 📋 Test Case 5: Like a Post

| Field              | Value |
|--------------------|-------|
| **Test ID**        | 5 |
| **Description**    | Like a Post |
| **Pre-condition**  | User is logged in |
| **Test Steps**     | 1. Click like icon<br>2. Observe UI change |
| **Test Data**      | - |
| **Expected Result**| Like count increases, icon updates, user ID added to Firestore |
| **Actual Result**  | All expected results occurred |
| **Status**         | ✅ Pass |

---

## 📋 Test Case 6: Search Bar Suggestions

| Field              | Value |
|--------------------|-------|
| **Test ID**        | 6 |
| **Description**    | Search bar - live user profile suggestion filtering |
| **Pre-condition**  | User is logged in |
| **Test Steps**     | 1. Click search bar<br>2. Type 'Naz'<br>3. View dropdown<br>4. Click on user |
| **Test Data**      | "Naz" |
| **Expected Result**| Suggestions appear and match query |
| **Actual Result**  | Dropdown appeared, matches shown, navigation worked |
| **Status**         | ✅ Pass |

---

## 📋 Test Case 7: Send Message in Chat

| Field              | Value |
|--------------------|-------|
| **Test ID**        | 7 |
| **Description**    | Send message through chat |
| **Pre-condition**  | User has active chat |
| **Test Steps**     | 1. Open chat<br>2. Type message<br>3. Click send |
| **Test Data**      | "hello Laith" |
| **Expected Result**| Message is sent |
| **Actual Result**  | Message sent to Laith |
| **Status**         | ✅ Pass |

---

## 📋 Test Case 8: Search Result Navigation

| Field              | Value |
|--------------------|-------|
| **Test ID**        | 8 |
| **Description**    | Click on search suggestion navigates to profile |
| **Pre-condition**  | Dropdown with suggestions is visible |
| **Test Steps**     | 1. Type 'Mo'<br>2. Click a suggestion |
| **Test Data**      | "Mo" |
| **Expected Result**| Redirect to user profile |
| **Actual Result**  | Redirected to correct profile |
| **Status**         | ✅ Pass |

---

## 📋 Test Case 9: Create New Chat

| Field              | Value |
|--------------------|-------|
| **Test ID**        | 9 |
| **Description**    | Create new chat with user |
| **Pre-condition**  | User is logged in |
| **Test Steps**     | 1. Go to chat page<br>2. Click 'new chat'<br>3. Select user<br>4. Click create |
| **Test Data**      | "nazieh" |
| **Expected Result**| Chat session is created |
| **Actual Result**  | New chat created |
| **Status**         | ✅ Pass |

---

## 📋 Test Case 10: Dashboard Navigation

| Field              | Value |
|--------------------|-------|
| **Test ID**        | 10 |
| **Description**    | Dashboard button redirects to dashboard |
| **Pre-condition**  | Admin/staff user is logged in |
| **Test Steps**     | 1. Click 'Dashboard' in nav<br>2. Check if redirected |
| **Test Data**      | - |
| **Expected Result**| User lands on /dashboard |
| **Actual Result**  | Navigation successful |
| **Status**         | ✅ Pass |


---
[Test Cases Sheets](https://docs.google.com/spreadsheets/d/1W9d2UAcOOUggE-z3qCF8Ko-atSYCBOXSf7us2VueuGU/edit?usp=sharing)