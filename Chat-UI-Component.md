# Chat UI Component Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

### Owned by
**CodeX Team**

**Developer Name**

**Designer Name**

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [ ] Design Manager Name | Date: 

### Signed off by
- [ ] Product Owner Radoslav Mirchev | Date: 
- [ ] Platform Architect Radoslav Karaivanov| Date: 

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1       | Galina Edinakova  | April 11, 2025 | Initial User and Developer Stories |

## <a name='overview'>1. Overview</a>

### Objectives
> **Define the high-level goals**
> **End-to-end user experience [prototype](www.example.com)**

### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**
#### Core chatting experience
1. Message Input & Sending
- Users can type multi-line text in the input field.
- Customizable action buttons are available with different functionalities (like attach).
- When applicable, context chips appear next to the action buttons.
- Pressing “Enter” or clicking “Send” emits a message-send event with the correct payload.
- The message appears instantly in the chat window once sent.
2. Message List Rendering
- Messages are displayed chronologically with the most recent one at the bottom.
- The sender's name, avatar (if available), and timestamp are shown.
- Messages from the current user are styled/aligned differently from others.
- A customizable header area is displayed at the top.
3. Real-Time Messaging
- New incoming messages from a backend are rendered automatically.
- The chat scrolls to the latest message when a new message is received.
- An area for displaying custom content like context chips, attachments, etc. is displayed at the bottom of the message.
- The message ends with a footer actions area.
4. Typing Indicator
- A typing indicator appears when another user is typing/ some response is being generated.
- The typing indicator disappears after a set timeout or when a message is sent.
5. Basic Styling Customization
- Developers can customize colors and fonts using CSS variables or exposed parts.
- The component respects inherited themes or accepts a theme config object.
6. Lifecycle & Events
- The component fires lifecycle events (message-send, message-received, user-typing) for backend integration.
- All events include sufficient payloads (e.g., sender info, timestamp, content).
7. Accessibility
- The component supports keyboard navigation (e.g., input focus, emoji picker access).
- ARIA roles and labels are used where appropriate (e.g., role="log" for the message list).

#### Enhanced chatting experience
1. File Attachment Support
- The user can select and attach a file (e.g., image, document, etc.).
- The selected file appears as a visual preview (e.g., thumbnail or icon).
- A file-upload event is emitted or file is automatically uploaded depending on implementation.
2. Message Formatting
- Supports bold, italic, code, lists, and links.
- Formatting is preserved in both sent and received messages.
- Injection attacks (e.g., script tags) are sanitized.
3. Message Status (Pending, Sent, Delivered, Read)
- The component visually shows message status (icons or labels).
- Developers can update message status dynamically (e.g., via setMessageStatus() or similar API).
4. Avatars
- Developers can pass user avatar URLs.
- Messages show avatars alongside usernames (optional for current user).
5. Emojis
- Users can open an emoji picker and insert emojis into messages.
- Emojis are rendered properly inline in the message bubble.
6. URL & File Preview
- When a user pastes a URL, a preview card (title, image, description) is displayed.
- Uploaded files (e.g., images) are shown as thumbnails.
- Links in messages open in a new tab securely (target="_blank" rel="noopener").
7. Answer Suggestions
- Quick reply buttons appear when suggestions are passed via a prop or event.
- Clicking/tapping a suggestion sends the associated text as a message.
8. Notifications
- The component fires an event (message-notification) when a new message is received and the chat is not focused.
- If enabled, the component shows browser or in-app notifications.
9. Group Chat Support
- Multiple users' messages are distinguishable by name and avatar.
- The component optionally displays a participants list or active users indicator.

#### General
1. The component adapts its layout and appearance to different screen sizes (desktop, tablet, mobile).
2. Localization (i18n)
- All UI strings (e.g., “Send”, “Typing…”, timestamps) are localizable.
- The component supports both LTR and RTL text directions.
3. The component handles unexpected input gracefully (e.g., empty messages, invalid file types).
4. No console errors or memory leaks during use.
5. Unit and/or integration tests are written for each feature.
...

## <a name='user-stories'>2. User Stories</a>

> **Elaborate more on the multi-facetted use cases**

**Developer stories:**

- As a developer, I want to create a web component that can display a list of chat messages, so that users can see the conversation history.
- As a developer, I want to add a multi-line input field and a send button to the chat component, so that users can type and send new messages.
- As a developer, I want to add customizable action buttons, so that users can 
- As a developer, I want to be able to easily style and theme the chat component, so that it can match the look and feel of different applications.
- As a developer, I want the chat component to display the timestamp for each message, so that users can see when each message was sent.
- As a developer, I want the chat component to optionally display user avatars, so that users can easily identify different participants in the conversation.
- As a developer, I want the chat component to handle scrolling appropriately and indicate new messages, so that users can easily follow the conversation, especially in long chats.
- As a developer, I want the chat component to be able to display different types of messages (e.g., system join/leave messages), so that important non-user messages can be displayed within the chat flow.
- As a developer, I want the chat component to handle input validation and provide basic error feedback, so that users are informed if their input is invalid (e.g., empty message).
- As a developer, I want to ensure the chat component is accessible to users with disabilities, so that everyone can effectively use the chat interface.
- As a developer, I want to ensure the chat component performs well even with a large number of messages, so that the user experience remains smooth.

**End-user stories:**

### Core chatting functionality
- As a user, I want to be able to send text messages so that I can communicate with others in real-time.
- As a user, I want to see messages from other users appear instantly in the chat, so I can have a fluid, real-time conversation without refreshing the page.
- As a user, I want to see the sender’s name and the time a message was sent, so I have context on who said what and when.
- As a user, I want to see when the other person is typing, so I know a response is coming and don’t interrupt or leave prematurely.
- As a user, I want to have a clear and organized view of the conversation history so that I can easily follow the discussion.
- As a user, I want to be able to search within the chat history so that I can easily find past information.

### Enhanced chatting functionality
- As a user, I want to format my messages with bold, italics, lists, and links, so I can express myself more clearly and professionally.
- As a user, I want to be able to send and receive images so that I can share visual information.
- As a user, I want to be able to send and receive files (e.g., PDFs, documents) so that I can share important resources.
- As a user, I want to see previews of links that are shared so that I can understand what the link is about before clicking.
- As a user, I want to insert emojis into my messages, so I can better express emotions and reactions in the conversation.
- As a user, I want to be able to react to messages with emojis so that I can quickly express my feelings.
- As a user, I want to see the status of my sent messages (e.g., pending, sent, delivered, read) so that I know if my message has reached the recipient.
- As a user, when I am typing a message, I want to see relevant answer suggestions so that I can respond quickly and efficiently.

## <a name='functionality'>3. Functionality</a>

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**


3.1. End-User Experience 
> ** Integration scenarios or functionality with other features/components [prototype](www.example.com)
> ** End-to-end user experience[prototype](www.example.com)
> ** Prepared design files for styling e.g. interplay with features and light/dark variants [design hand-off](www.example.com)

3.2. Developer Experience 

3.3. Globalization/Localization 

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. Keyboard Navigation

|Keys|Description|
|----|-----------|
|    |           |

3.5. API

### Options

|Name|Description|Type|Default value|Valid values|
|--|--|--|--|--|
|  |  |  |  |  |

### Methods

|Name|Description|Return type|Parameters|
|--|--|--|--|
|  |  |  |  |

### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
|  |  |  |  |

## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**
* Scenario 1:
* scenario 2:

## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**

> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>
> **Specify all referenced external sources**
