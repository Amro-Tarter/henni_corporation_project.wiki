<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Test Cases Documentation</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .header::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
            animation: pulse 4s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); opacity: 0.7; }
            50% { transform: scale(1.1); opacity: 0.3; }
        }

        .header h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
        }

        .header p {
            font-size: 1.1rem;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        .table-container {
            overflow-x: auto;
            margin: 0;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 14px;
        }

        th {
            background: linear-gradient(135deg, #3498db 0%, #2980b9 100%);
            color: white;
            padding: 15px 12px;
            text-align: left;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            position: sticky;
            top: 0;
            z-index: 10;
            border-right: 1px solid rgba(255, 255, 255, 0.2);
        }

        th:last-child {
            border-right: none;
        }

        td {
            padding: 15px 12px;
            border-bottom: 1px solid #e8f4f8;
            vertical-align: top;
            line-height: 1.5;
            transition: background-color 0.3s ease;
        }

        tr:hover td {
            background-color: #f8fbff;
        }

        .test-id {
            background: linear-gradient(135deg, #e3f2fd 0%, #bbdefb 100%);
            font-weight: bold;
            text-align: center;
            color: #1565c0;
            border-radius: 8px;
            min-width: 60px;
        }

        .test-description {
            font-weight: 600;
            color: #2c3e50;
            max-width: 200px;
        }

        .pre-condition {
            font-style: italic;
            color: #7f8c8d;
            max-width: 150px;
        }

        .test-steps {
            max-width: 300px;
        }

        .test-steps ol {
            margin: 0;
            padding-left: 20px;
        }

        .test-steps li {
            margin-bottom: 8px;
            color: #34495e;
        }

        .test-data {
            background: #f8f9fa;
            border-radius: 6px;
            padding: 8px;
            font-family: 'Courier New', monospace;
            font-size: 12px;
            color: #495057;
            max-width: 200px;
        }

        .expected-results, .actual-results {
            max-width: 250px;
            line-height: 1.6;
        }

        .expected-results {
            color: #27ae60;
        }

        .actual-results {
            color: #2980b9;
        }

        .status {
            text-align: center;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1px;
            padding: 8px 12px;
            border-radius: 20px;
            min-width: 80px;
        }

        .pass {
            background: linear-gradient(135deg, #2ecc71 0%, #27ae60 100%);
            color: white;
            box-shadow: 0 4px 15px rgba(46, 204, 113, 0.3);
        }

        .fail {
            background: linear-gradient(135deg, #e74c3c 0%, #c0392b 100%);
            color: white;
            box-shadow: 0 4px 15px rgba(231, 76, 60, 0.3);
        }

        .notes {
            font-style: italic;
            color: #8e44ad;
            max-width: 200px;
            background: #fdf7ff;
            padding: 8px;
            border-radius: 6px;
            border-left: 4px solid #9b59b6;
        }

        .arabic-text {
            direction: rtl;
            font-weight: bold;
            color: #8e44ad;
        }

        .highlight-input {
            background: #fff3cd;
            padding: 2px 6px;
            border-radius: 4px;
            border: 1px solid #ffeaa7;
            font-weight: bold;
        }

        .overflow-text {
            max-width: 200px;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
            cursor: pointer;
            position: relative;
        }

        .overflow-text:hover {
            white-space: normal;
            word-wrap: break-word;
        }

        @media (max-width: 768px) {
            .container {
                margin: 10px;
                border-radius: 15px;
            }
            
            .header h1 {
                font-size: 2rem;
            }
            
            table {
                font-size: 12px;
            }
            
            th, td {
                padding: 10px 8px;
            }
        }

        .stats {
            display: flex;
            justify-content: space-around;
            padding: 20px;
            background: #f8f9fa;
            border-top: 1px solid #dee2e6;
        }

        .stat-item {
            text-align: center;
            padding: 15px;
            border-radius: 12px;
            background: white;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            min-width: 120px;
        }

        .stat-number {
            font-size: 2rem;
            font-weight: bold;
            color: #2c3e50;
        }

        .stat-label {
            color: #7f8c8d;
            font-size: 0.9rem;
            margin-top: 5px;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🧪 Test Cases Documentation</h1>
            <p>Comprehensive test execution results and analysis</p>
        </div>

        <div class="table-container">
            <table>
                <thead>
                    <tr>
                        <th>Test ID</th>
                        <th>Test Description</th>
                        <th>Pre-condition</th>
                        <th>Test Steps</th>
                        <th>Test Data (Inputs)</th>
                        <th>Expected Results</th>
                        <th>Actual Results</th>
                        <th>Pass/Fail</th>
                        <th>Notes</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td class="test-id">1</td>
                        <td class="test-description">Create New Project</td>
                        <td class="pre-condition">Admin is signed-in</td>
                        <td class="test-steps">
                            <ol>
                                <li>In Public page Scroll down to projects section</li>
                                <li>Click on <span class="arabic-text">צפו בל הפרויקטים שלנו</span> button</li>
                                <li>Choose <span class="arabic-text">פרויקטי אדמה</span></li>
                                <li>Click on <span class="arabic-text">הוסף פרויקט חדש</span> card</li>
                                <li>Fill up the form</li>
                                <li>Click on <span class="arabic-text">הוסף פרויקט</span> button</li>
                            </ol>
                        </td>
                        <td class="test-data">
                            <strong>Title:</strong> "בנייה מאדמה"<br>
                            <strong>Location:</strong> "Jaffa"<br>
                            <strong>Date:</strong> "10/06/2025"<br>
                            <strong>Photo:</strong> ""<br>
                            <strong>Description:</strong> "Plan plants with team"
                        </td>
                        <td class="expected-results">Project saved in Firestore, appears in projects list</td>
                        <td class="actual-results">Project saved in Firestore, appears in project list</td>
                        <td class="status pass">Pass</td>
                        <td class="notes">-</td>
                    </tr>

                    <tr>
                        <td class="test-id">2</td>
                        <td class="test-description">Subscribe to Newsletter</td>
                        <td class="pre-condition">-</td>
                        <td class="test-steps">
                            <ol>
                                <li>On the navigation bar (header), click on <span class="arabic-text">אודות העמותה</span></li>
                                <li>Click on <span class="arabic-text">הרשמו לניזלטר</span></li>
                                <li>A pop up appears with a field</li>
                                <li>Click on <span class="arabic-text">הירשם</span></li>
                            </ol>
                        </td>
                        <td class="test-data">
                            <span class="highlight-input">"laith"</span>
                        </td>
                        <td class="expected-results">Display validation message: "Please include an '@' in the email address. '[input]' is missing an '@'."</td>
                        <td class="actual-results">Validation message displayed: "Please include an '@' in the email address. 'laith' is missing an '@'."</td>
                        <td class="status pass">Pass</td>
                        <td class="notes">-</td>
                    </tr>

                    <tr>
                        <td class="test-id">3</td>
                        <td class="test-description">Add Comment to a Post</td>
                        <td class="pre-condition">User is registered</td>
                        <td class="test-steps">
                            <ol>
                                <li>Locate the post you want to comment on in the main feed (center area of the page)</li>
                                <li>Under the post, find the comment input field labeled: <span class="arabic-text">הוסף תגובה...</span></li>
                                <li>Click into the input field to activate it</li>
                                <li>Type your comment</li>
                                <li>Click the send button (<span class="arabic-text">שלח</span> with paper-plane icon) to submit the comment</li>
                                <li>The new comment appears immediately in the list below the input</li>
                            </ol>
                        </td>
                        <td class="test-data">
                            <div class="overflow-text" title="aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa (a: repeated 500 times)">
                                "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa" (a: repeated 500 times)
                            </div>
                        </td>
                        <td class="expected-results">The new comment instantly appears wrapped below the post without page reload</td>
                        <td class="actual-results">The text overflowed horizontally without wrapping</td>
                        <td class="status fail">Failed</td>
                        <td class="notes">No visual max-length enforcement was shown before/after submit</td>
                    </tr>

                    <tr>
                        <td class="test-id">4</td>
                        <td class="test-description">Upload Profile Picture</td>
                        <td class="pre-condition">User is logged in</td>
                        <td class="test-steps">
                            <ol>
                                <li>Open the current user profile</li>
                                <li>Click on the profile picture</li>
                                <li>Choose a photo from the device</li>
                            </ol>
                        </td>
                        <td class="test-data">
                            Uploaded a random photo from the device
                        </td>
                        <td class="expected-results">The new photo appears as the profile picture of the user</td>
                        <td class="actual-results">The profile picture changed successfully</td>
                        <td class="status pass">Pass</td>
                        <td class="notes">-</td>
                    </tr>

                    <tr>
                        <td class="test-id">5</td>
                        <td class="test-description">Like a Post</td>
                        <td class="pre-condition">User is logged in and viewing a post</td>
                        <td class="test-steps">
                            <ol>
                                <li>Locate the like icon (thumbs up) under a post</li>
                                <li>Click the like button</li>
                            </ol>
                        </td>
                        <td class="test-data">
                            -
                        </td>
                        <td class="expected-results">
                            1. Like count increases by 1<br>
                            2. Icon changes to indicate 'liked' state<br>
                            3. User ID is added to the 'likes' array in Firestore
                        </td>
                        <td class="actual-results">
                            1. Like count incremented successfully<br>
                            2. Thumbs-up icon changed color to indicate liked<br>
                            3. User ID stored in Firestore post.likes
                        </td>
                        <td class="status pass">Pass</td>
                        <td class="notes">-</td>
                    </tr>

                    <tr>
                        <td class="test-id">6</td>
                        <td class="test-description">Search bar - live user profile suggestion filtering</td>
                        <td class="pre-condition">User is logged in and on the home page with visible search bar</td>
                        <td class="test-steps">
                            <ol>
                                <li>Click the search bar in the header</li>
                                <li>Start typing a partial name</li>
                                <li>Observe the dropdown suggestions</li>
                                <li>Select a user from the list</li>
                            </ol>
                        </td>
                        <td class="test-data">
                            <span class="highlight-input">"Naz"</span>
                        </td>
                        <td class="expected-results">
                            1. A dropdown appears with matching user profiles<br>
                            2. The list filters dynamically as you type<br>
                            3. Clicking on a suggestion navigates to that user's profile
                        </td>
                        <td class="actual-results">
                            1. Dropdown appeared immediately after typing<br>
                            2. Matches like 'Nazieh', 'Naz'
                        </td>
                        <td class="status pass">Pass</td>
                        <td class="notes">-</td>
                    </tr>

                    <tr>
                        <td class="test-id">7</td>
                        <td class="test-description">Sending A Message through the chats</td>
                        <td class="pre-condition">User logged in and have a chat with a friend</td>
                        <td class="test-steps">
                            <ol>
                                <li>Open the chat page</li>
                                <li>Choose which chat the user wants to send message to</li>
                                <li>Click on the typing bar and start typing</li>
                                <li>Click the send button</li>
                            </ol>
                        </td>
                        <td class="test-data">
                            <span class="highlight-input">"hello Laith"</span>
                        </td>
                        <td class="expected-results">The message sent to Laith</td>
                        <td class="actual-results">The message sent to Laith</td>
                        <td class="status pass">Pass</td>
                        <td class="notes">-</td>
                    </tr>

                    <tr>
                        <td class="test-id">8</td>
                        <td class="test-description">Clicking on a search suggestion navigates to the selected user's profile page</td>
                        <td class="pre-condition">User has typed a valid query and sees dropdown suggestions</td>
                        <td class="test-steps">
                            <ol>
                                <li>Type a partial user name in the search bar</li>
                                <li>Wait for dropdown to populate</li>
                                <li>Click on one of the suggested user names</li>
                            </ol>
                        </td>
                        <td class="test-data">
                            <span class="highlight-input">"Mo"</span>
                        </td>
                        <td class="expected-results">User is redirected to the selected user's profile page</td>
                        <td class="actual-results">The user is redirected to the wanted profile page</td>
                        <td class="status pass">Pass</td>
                        <td class="notes">-</td>
                    </tr>

                    <tr>
                        <td class="test-id">9</td>
                        <td class="test-description">Create a new chat</td>
                        <td class="pre-condition">User is logged in and opened the chat page</td>
                        <td class="test-steps">
                            <ol>
                                <li>Open the chat page</li>
                                <li>Navigate from the side bar to private chats</li>
                                <li>Click on "new chat" button</li>
                                <li>Choose the user you want to create chat with from the dropdown list</li>
                                <li>Click on the "create" button</li>
                            </ol>
                        </td>
                        <td class="test-data">
                            Choosing <span class="highlight-input">"nazieh"</span> as the user to create chat with
                        </td>
                        <td class="expected-results">A new chat is created between the two users and ready to send messages to</td>
                        <td class="actual-results">A new chat is created between the two users and ready to send messages to</td>
                        <td class="status pass">Pass</td>
                        <td class="notes">-</td>
                    </tr>

                    <tr>
                        <td class="test-id">10</td>
                        <td class="test-description">Verify that clicking the Dashboard button in the navigation bar redirects the user to the dashboard page</td>
                        <td class="pre-condition">User is logged in role admin or staff</td>
                        <td class="test-steps">
                            <ol>
                                <li>Locate and click the 'Dashboard' button in the top navigation bar</li>
                                <li>Observe if user is redirected</li>
                            </ol>
                        </td>
                        <td class="test-data">
                            -
                        </td>
                        <td class="expected-results">User is navigated to the dashboard page</td>
                        <td class="actual-results">User is navigated accordingly</td>
                        <td class="status pass">Pass</td>
                        <td class="notes">-</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <div class="stats">
            <div class="stat-item">
                <div class="stat-number">10</div>
                <div class="stat-label">Total Tests</div>
            </div>
            <div class="stat-item">
                <div class="stat-number" style="color: #27ae60;">9</div>
                <div class="stat-label">Passed</div>
            </div>
            <div class="stat-item">
                <div class="stat-number" style="color: #e74c3c;">1</div>
                <div class="stat-label">Failed</div>
            </div>
            <div class="stat-item">
                <div class="stat-number" style="color: #f39c12;">90%</div>
                <div class="stat-label">Success Rate</div>
            </div>
        </div>
    </div>
</body>
</html>