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
| 2       | Galina Edinakova  | May 2, 2025    | Updated user stories |
| 3       | Galina Edinakova | May 5, 2025 | Adding API & automation scenarios |
| 3.1     | George Abraham | Jun 26, 2025 | User experience when using AI chat|
| 3.2     | Teodosia Hristodorova | Jul 2, 2025 | Update API |
| 3.3     | Teodosia Hristodorova | Jul 17, 2025 | Add initial keyboard navigation |
| 3.4     | Dimitar Dimitrov | Jul 17, 2025 | Add info about sanitizing and formatting message |
| 3.5     | Dimitar Dimitrov | Jul 29, 2025 | Extract planned features in different sections |
| 3.6     | Dimitar Dimitrov | Aug 28, 2025 | Updated properties, events, methods and descriptions |

## <a name='overview'>1. Overview</a>
The chat component is a reusable web component that provides a chat interface for user input and message display. It is designed to be flexible, themeable, and easy to integrate into various web applications.

### Objectives
> **High-level goals**
- Render a user-friendly chat interface.
- Support sending and receiving messages.
- Allow customization of styles and behavior via attributes and slots.
- Emit events for external interaction (e.g., sending messages).

> **End-to-end user experience **

PoC: https://github.com/IgniteUI/igniteui-webcomponents/pull/1674

### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**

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

#### Core chatting experience 
1. Message Input & Sending
- As a developer, I want to implement a multi-line text input field that grows with content so users can compose comfortably.
- As a developer, I want to create a customizable slot or config for action buttons so features like attachments can be plugged in.
- As a developer, I want to conditionally render context chips near the input area based on passed props or application state.
- As a developer, I want to handle both keyboard (Enter) and button-based sends, emitting a message-created event with the message payload.
- As a developer, I want to optimistically render the message in the list upon send to ensure snappy user experience.
2. Message List Rendering
- As a developer, I want to render messages in a scrollable container in chronological order with appropriate metadata (sender, avatar, timestamp).
- As a developer, I want to differentiate message styling based on the sender (e.g., "self" vs "others") using dynamic class binding or slots.
- As a developer, I want to auto-scroll to the newest message when new content arrives, unless the user has scrolled away from the bottom.
- As a developer, I want to support custom content render areas for context chips or attachments beneath message bubbles.
3. Typing Indicator
- As a developer, I want to show a typing indicator based on backend events or input debounce, and hide it after a timeout or message send.
- As a developer, I want the typing state to be synchronized across clients using a publish-subscribe or socket event system. /Application scenario/
4. File Attachment Support
- As a developer, I want to implement file input and drag-drop support that allows file selection and previews before sending.
- As a developer, I want to emit a file-upload event with file metadata to allow upload handling externally.
5. Answer Suggestions
- As a developer, I want to support quick-reply suggestions passed as props or received via events.
- As a developer, I want to send a message immediately when a quick reply is selected, using the same message-created logic.
6. Message rendering
- As a developer, I want to define a common Renderer interface (or base class) for message rendering, so that new rendering formats can be added easily in the future.
- As a developer, I want to implement a PlainTextRenderer that outputs unformatted text, so that it can be used as the default fallback.
- As a developer, I want to implement a MarkdownRenderer that parses and renders Markdown syntax, so that users can send formatted messages using Markdown.
- As a developer, I want to implement a mechanism that selects the appropriate renderer based on user settings or message metadata, so that messages are rendered consistently according to user preferences.
- As a developer, I want to sanitize Markdown-rendered output to prevent XSS or unsafe HTML injection, so that the chat remains secure for all users.
7. Basic Styling Customization
- As a developer, I want to expose CSS variables or use ::part selectors for theming support.
- As a developer, I want to allow passing a theme config object or inherit from global styles for flexible design integration.
8. Lifecycle & Events
- As a developer, I want to emit structured lifecycle events (message-created, user-typing) with full metadata for external service integration.
- As a developer, I want to validate and sanitize all emitted event payloads to ensure consistency and reliability.
9. Accessibility
- As a developer, I want to support keyboard shortcuts and tab navigation for all interactive elements.
- As a developer, I want to use proper ARIA roles and labels (e.g., role="log") for screen reader support.

#### Chatting experience - Planned features

1. Message Status (Pending, Sent, Delivered, Read)
- As a developer, I want to support message states via status flags and update message rendering accordingly.
- As a developer, I want to expose an API to update message statuses dynamically based on backend responses.
2. Avatars
- As a developer, I want to allow passing avatar URLs for each user.
- As a developer, I want to render avatars alongside sender names within each message item.
3. Emojis
- As a developer, I want to integrate an emoji picker component that inserts emojis into the input field.
- As a developer, I want emojis to render inline within message content using Unicode or image fallback.
- As a developer, I want to support emoji reactions through a contextual reaction menu per message.
4. URL & File Preview
- As a developer, I want to detect and parse pasted URLs and generate preview cards (title, description, image) using a metadata fetch API.
- As a developer, I want to display file thumbnails or icons for supported types in a visually consistent way.
- As a developer, I want to ensure that URLs open in a new, secure tab using rel="noopener noreferrer".
5. Search
- As a developer, I want to implement a search function over message content using keyword indexing or text filtering.
- As a developer, I want to highlight matched keywords in the message list for better visibility.
- As a developer, I want to implement navigation (next/previous) through search results and scroll to the relevant message.
6. Contextual Actions
- As a developer, I want to implement a contextual menu on right-click or long-press with actions like Copy and Reply.
- As a developer, I want each contextual action to emit corresponding events or trigger internal handlers.

**End-user stories:**

#### Core Chatting Experience
1. Message Input & Sending
 - As a user, I want to type multi-line messages in the input field so I can write longer thoughts without interruption.
 - As a user, I want to use action buttons (like attach) to perform additional actions while composing a message.
 - As a user, I want to see helpful context chips next to action buttons when relevant so I can better understand the current conversation state.
 - As a user, I want to send messages using either the Enter key or a Send button so I can choose my preferred input method.
 - As a user, I want my message to appear instantly in the chat after sending so the interaction feels responsive.
 - As a user, I want unsent messages content to be preserved across sessions.
2. Message List Rendering
- As a user, I want to see messages displayed in order from oldest to newest, with the most recent at the bottom, so I can follow the conversation easily.
- As a user, I want to see each sender's name, avatar (if available), and timestamp next to their messages to understand who said what and when.
- As a user, I want my messages styled differently from others so I can visually distinguish my own contributions.
- As a user, I want the chat to scroll to the latest message automatically so I don’t miss any incoming content.
- As a user, I want to see additional contextual content (like attachments or chips) beneath the message text when relevant.
- As a user, I want to see footer actions for each message so I can interact with them when needed.
3. Typing Indicator
- As a user, I want to see a typing indicator when another person is typing so I know a response is on the way.
- As a user, I want the typing indicator to disappear when the person stops typing or sends a message to avoid confusion.
4. File Attachment Support
- As a user, I want to attach files like images or documents to my message so I can share more than just text.
- As a user, I want to see a preview of my attached file before sending so I know I picked the right one.
5. Answer Suggestions
- As a user, I want to see quick-reply buttons based on suggestions so I can respond faster.
- As a user, I want clicking a suggestion to immediately send it as a message for smooth interaction.
6. Message rendering
- As a user, I want messages to be rendered as plain text by default, so that my basic communication is reliably displayed without formatting issues.
- As a user, I want to be able to use Markdown syntax (like **bold**, *italic*, # headings) in my messages, so that I can express myself with simple text formatting.
- As a user, I want to have the option to disable Markdown rendering, so that special characters are shown as-is instead of being formatted.
7. Accessibility
- As a user, I want to navigate the chat component using just a keyboard so I can use it without a mouse.
- As a user, I want screen readers to describe the chat correctly using ARIA roles (e.g., role="log") so I can stay informed while navigating.

#### Chatting experience - Planned features

1. Message Status (Pending, Sent, Delivered, Read)
- As a user, I want to see visual indicators showing the status of my messages (e.g., sent, delivered, read) so I know their progress.
2. Avatars
- As a user, I want to see avatars next to usernames to better identify participants.
3. Emojis
- As a user, I want to open an emoji picker and insert emojis into my message to express myself.
- As a user, I want emojis to render properly within the message bubble to keep messages visually engaging.
- As a user, I want to react to messages using emojis for lightweight feedback.
4. URL & File Preview
- As a user, I want a preview card to show up when I paste a URL so I can get a quick sense of the content.
- As a user, I want uploaded images and files to be shown as thumbnails or previews so I can see what was shared at a glance.
- As a user, I want links in messages to open in a new tab so I don’t lose my chat session.
5. Search
- As a user, I want to search chat history using keywords to quickly find relevant messages.
- As a user, I want matching search results to be highlighted to help me scan quickly.
- As a user, I want to navigate through results using "next" and "previous" buttons so I can find the exact message.
6. Contextual Actions
- As a user, I want to right-click (or tap and hold) on a message to bring up options like Copy and Reply so I can take quick actions on individual messages.
7. Time breaks
- As a user, I want to see time breaks in the chat (e.g., “Yesterday”, “2 hours later”), so that I can easily understand the flow and timing of the conversation.

## <a name='functionality'>3. Functionality</a>

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**


3.1. End-User Experience 

Figma specification: 

1. [Material light](https://www.figma.com/design/yXNLb6Yfxzu4S3ruqkcvg7/AI-Chat-Component---Material-Theme?node-id=1-10336&m=dev)
2. [Indigo theme](https://www.figma.com/design/oyCqNZd4VJlNjnxvMC7dAW/AI-Chat-Component---Indigo-Theme?node-id=1-10336&m=dev)
3. [Bootstrap](https://www.figma.com/design/bulROSTu5FiC8ui4yd9zzv/AI-Chat-Component---Bootstrap-Theme?node-id=1-10336&m=dev)
4. [Fluent](https://www.figma.com/design/4qeEuCoAefRvfIHMv17BuA/AI-Chat-Component---Fluent-Theme?node-id=1-10336&m=dev)

> ** Integration scenarios or functionality with other features/components [prototype](www.example.com)
> ** End-to-end user experience[prototype](www.example.com)
> ** Prepared design files for styling e.g. interplay with features and light/dark variants [design hand-off](www.example.com)

3.2. Developer Experience 

##### Component structure
```html
  |─────────────────────────────────────────────|
  │             Chat Message Area               │
  │  [msg1] [msg2] [msg3] ...                   │
  ├─────────────────────────────────────────────┤
  │ [ Input Field              ] [ Send Button ]│
  |─────────────────────────────────────────────|
```

##### Component declaration
```html
<igc-chat
    .currentUserId=${currentUserId}
    .messages=${initialMessages}
    .options=${initialOptions}
>
</igc-chat>
```

3.3. Globalization/Localization 

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. Keyboard Navigation

|Keys|Description|
|----|-----------|
| Tab / Shift+Tab | Moves the focus between the tabbable elements in the header (if there are such), message list, file upload button, textarea, send button, attachments chips |
| Enter | On suggestion chip, when the textarea is focused or when the send button is focused, would create new message and add it to the list |


When the message list is focused, the recent message in the list is marked as active and the following key combinations are applicable:
|Keys|Description|
|----|-----------|
| Arrow Down | Activates the message below |
| Arrow Up | Activates the message above |
| Home | Activates the first message in the chat |
| End | Activates the last message in the chat |

3.5. API

## Generic chat model

### IgcChatComponent

```typescript
/**
   * The list of chat messages currently displayed.
   * 
   * This includes both user and response messages.
   */
  @property({ reflect: true, attribute: false })
  public messages: IgcMessage[] = [];

  /**
   * Controls the chat configuration and how it will be displayed.
   */
   @property({ attribute: false })
   public options?: IgcChatOptions;

  /**
   * The chat message currently being composed but not yet sent.
   * Includes the draft text and any attachments.
   */
  @property({ reflect: true, attribute: false })
  public draftMessage?: { text: string; attachments: IgcMessageAttachment[]; };

  /** The resource strings of the chat. */
  @property({ attribute: false })
  public resourceStrings = IgcChatResourceStringEN;

  /**
   * Scrolls the view to a specific message by id.
   * @param messageId - The id of the message to scroll to.
   */
  public scrollToMessage(messageId: string);
```

### IgcMessage

```typescript
/**
 * Represents a message in the chat.
 */
export interface IgcMessage {
  /**
   * A unique identifier for the message.
   */
  id: string;

  /**
   * The textual content of the message.
   */
  text: string;

  /**
   * The identifier or name of the sender of the message.
   */
  sender: string;

  /**
   * The timestamp indicating when the message was sent.
   */
  timestamp: Date;

  /**
   * Optional list of attachments associated with the message,
   * such as images, files, or links.
   */
  attachments?: IgcMessageAttachment[];
}
```

### IgcMessageAttachment
```typescript
/**
 * Represents a file or media attachment associated with a chat message.
 */
export interface IgcMessageAttachment {
  /**
   * A unique identifier for the attachment.
   */
  id: string;

  /**
   * The display name of the attachment (e.g. file name).
   */
  name: string;

  /**
   * The URL from which the attachment can be downloaded or viewed.
   * Typically used for attachments stored on a server or CDN.
   */
  url?: string;

  /**
   * The actual File object, if the attachment was provided locally (e.g. via upload).
   */
  file?: File;

  /**
   * The MIME type or a custom type identifier for the attachment (e.g. "image/png", "pdf", "audio").
   */
  type?: string;

  /**
   * Optional URL to a thumbnail preview of the attachment (e.g. for images or videos).
   */
  thumbnail?: string;
}
```

### IgcChatOptions
```typescript
export type IgcChatOptions = {
  /**
   * The ID of the current user. Used to differentiate between incoming and outgoing messages.
   */
  currentUserId?: string;
  /**
   * If `true`, prevents the chat from automatically scrolling to the latest message.
   */
  disableAutoScroll?: boolean;
  /**
   * If `true`, disables the ability to upload and send attachments.
   * Defaults to `false`.
   */
  disableInputAttachments?: boolean;
  /**
   * Indicates whether the other user is currently typing a message.
   */
  isTyping?: boolean;
  /**
   * The accepted files that could be attached.
   * Defines the file types as a list of comma-separated values (e.g. "image/*,.pdf") that the file input should accept.
   */
  acceptedFiles?: string;
  /**
   * Optional header text to display at the top of the chat component.
   */
  headerText?: string;
  /**
   * Optional placeholder text for the chat input area.
   * Provides a hint to the user about what they can type (e.g. "Type a message...").
   */
  inputPlaceholder?: string;
  /**
   * Suggested text snippets or quick replies that can be shown as user-selectable options.
   */
  suggestions?: string[];
  /**
   * Controls the position of the chat suggestions within the component layout.
   *
   * - `"below-input"`: Renders suggestions below the chat input area.
   * - `"below-messages"`: Renders suggestions below the chat messages area.
   *
   * Default is `"below-messages"`.
   */
  suggestionsPosition?: 'below-input' | 'below-messages';
  /**
   * Time in milliseconds to wait before dispatching a stop typing event.
   * Default is `3000`.
   */
  stopTypingDelay?: number;
  /**
   * A set of template override functions used to customize rendering of messages, attachments, etc.
   */
  templates?: Partial<IgcChatTemplates>;

  messageRenderer?: ChatMessageRenderer;
};
```

### IgcChatTemplates 
```typescript
export type IgcChatTemplates = {
  /**
   * Template for rendering the attachments of a message.
   */
  attachmentsTemplate?: (
    message: IgcMessage,
    ctx: { templates: Partial<IgcChatTemplates> }
  ) => unknown;

  /**
   * Template for rendering an attachment in a message.
   * This allows customization of how each attachment is displayed.
   */
  attachmentTemplate?: (
    attachment: IgcMessageAttachment,
    message: IgcMessage
  ) => unknown;

  /**
   * Template for rendering a custom header above the attachment in a message.
   */
  attachmentHeaderTemplate?: (
    attachment: IgcMessageAttachment,
    message: IgcMessage
  ) => unknown;

  /**
   * Template for rendering the main content of an attachment, such as a thumbnail or file preview.
   */
  attachmentContentTemplate?: (attachment: IgcMessageAttachment) => unknown;

  /**
   * Template for rendering an information in the header of a single chat message.
   * Use this to display data about the author of the message.
   */
  messageHeaderTemplate?: (message: IgcMessage) => unknown;

  /**
   * Template for rendering a single chat message.
   * Use this to customize message layout, formatting, or metadata.
   */
  messageTemplate?: MessageTemplate;

  /**
   * Template for rendering the actions available for a message (e.g. copy, like, dislike, regenerate).
   * This allows customization of the buttons or controls shown for each message.
   */
  messageActionsTemplate?: (message: IgcMessage) => unknown;

  /**
   * Template used to show an indicator when the other user is typing (e.g. “User is typing...”).
   */
  typingIndicatorTemplate?: unknown;

  /**
   * Template for customizing the text input element (usually a `<textarea>` or `<input>`).
   *
   * @param text - The current value of the text input.
   * @returns {unknown} A custom rendered representation of the text input.
   */
  textInputTemplate?: (text: string) => unknown;

  /**
   * Template for rendering additional controls in the message input area,
   * such as send buttons, emoji pickers, or voice recorders.
   */
  textAreaActionsTemplate?: () => unknown;

  /**
   * Template for rendering attachments that are currently queued for sending (in the input area).
   */
  textAreaAttachmentsTemplate?: AttachmentTemplate;

  /**
   * Template for rendering the suggestion prefix.
   */
  suggestionPrefixTemplate?: unknown;
};
```

## Chat model - Planned features

### IgcUser
```typescript
/**
 * Represents a user in the chat application.
*/
export interface IgcUser {
  /**
   * Unique identifier for the user.
   */
  id: string;

  /**
   * Display name of the user.
   */
  name: string;

  /**
   * Optional URL or path to the user's avatar image.
   */
  avatarUrl?: string;

  /**
   * Optional status of the user i.e., 'online', 'offline', 'away', etc.
   */
  status?: any;
}
```

### IgcMessageStatusType
```typescript
/**
 * Defines the status of a chat message in its delivery lifecycle.
 *
 * - `'sent'`: The message has been sent by the client.
 * - `'delivered'`: The message was successfully delivered to the recipient.
 * - `'read'`: The recipient has seen or opened the message.
 */
export type IgcMessageStatusType = 'sent' | 'delivered' | 'read';
```

### IgcMessageAttachmentType 
```typescript
/**
 * Defines the type of a message attachment.
 *
 * - `'image'`: A visual attachment such as a photo or screenshot.
 * - `'file'`: A general file attachment (e.g., PDF, DOCX, ZIP).
 */
export type IgcMessageAttachmentType = 'image' | 'file';
```

## IgcChatComponent

#### Properties

| Property       | Attribute        | Reflected | Property Type                      | Default | Description     |
| -------------- | ---------------- | --------- | ---------------------------------- | ------- | -------------------------------------------------------|
| messages | - | No | IgcMessage[] | [] | An array of messages to display in the chat window. Each message must conform to the IgcMessage interface. |
| options | - | No | IgcChatOptions | - | An object that defines the chat configuration and appearance. |
| draftMessage | - | No | { text: string, attachments: IgcMessageAttachment[] } | - | An object that defines the draft message that is still not sent. |
| resourceStrings | - | No | IgcChatResourceStrings | - | An object that defines the resource strings for the chat. |


#### Methods

| Name | Description | Return Type | Parameters |
| ---------- | ---------- | ---------- | ---------- |
| `scrollToMessage` | Scrolls the view to a specific message by id | `void` | `messageId` - The id of the message to scroll to |

#### Events

|Name|Description|Cancelable|Parameters|
|--|--|--|--|
| igcMessageCreated | Emitted when a message is created. |  true | `{ detail: IgcMessage, cancelable: true }` |
| igcMessageReact | Emitted when a message is reacted to. |  false | `{ detail: IgcMessage, reaction: string }` |
| igcTypingChange | Emitted when the user starts/stops typing a message. | false | `{ typing: boolean}` |
| igcAttachmentChange | Emitted when the file input checked state changes, it is removed or dropped. | false | `{ detail: IgcMessageAttachment, cancelable: true }` |
| igcAttachmentDrag | Fired when files are dragged over the chat input area. | false |  |
| igcAttachmentDrop | Fired when files are dropped in the chat input area. | false |  |
| igcAttachmentClick | Emitted on clicking a message attachment. | false | `{ detail: IgcMessage }` |
| igcInputFocus | Fired when the input element gains focus. | false |  |
| igcInputBlur | Fired when the input element loses focus. | false |  |
| igcInputChange | Fired when the input value changes. | false |  |

#### Slots

| Name      | Description                                                                                                 |
| --------- | ----------------------------------------------------------------------------------------------------------- |
| prefix | The prefix area of the chat header. |
| title | The title area of the chat header. |
| action | The action buttons area of the chat header. |
| empty-state | The message list when there are no messages. |
| suggestions | The suggestions area of the chat. |
| suggestions-header | The header of the suggestions area. |
| suggestions-actions | The actions area in the suggestions area. |
| suggestion | Each suggestion in the suggestions area. |

#### CSS parts

| Name | Description                                  |
| ---- | -------------------------------------------- |
| | |

#### CSS variables

| Name             | Description                                                                                              |
| ---------------- | -------------------------------------------------------------------------------------------------------- |
| | |

## IgcChatMessageListComponent

### Properties

| Property       | Attribute        | Reflected | Property Type                      | Default | Description     |
| -------------- | ---------------- | --------- | ---------------------------------- | ------- | -------------------------------------------------------|
| | | | | | |

#### Methods

| Name       | Type signature       | Description                                                                                        |
| ---------- | -------------------- | -------------------------------------------------------------------------------------------------- |
| | | |

#### Events

|Name|Description|Cancelable|Parameters|
|--|--|--|--|
|  |  |  |  |

#### Slots

| Name      | Description                                                                                                 |
| --------- | ----------------------------------------------------------------------------------------------------------- |
| | |

#### CSS parts

| Name | Description                                  |
| ---- | -------------------------------------------- |
| | |

#### CSS variables

| Name             | Description                                                                                              |
| ---------------- | -------------------------------------------------------------------------------------------------------- |
| | |

## IgcChatMessageComponent
 * Represents a single chat message component for use within a chat interface.
 * This component displays a message, supports user-based styling, and optionally allows reactions.
 * Message's text is sanitized with `DOMPurify` and formatting is processed with `marked`. If a custom `markdownRenderer` is provided in `IgcChatOptions`, message's text will be formatted accordingly.

#### Properties

| Property       | Attribute        | Reflected | Property Type                      | Default | Description     |
| -------------- | ---------------- | --------- | ---------------------------------- | ------- | -------------------------------------------------------|
| message | - | No | IgcMessage \| undefined | - | The message object to render within the chat message component. Contains content, sender, and optional metadata like timestamp or attachments. |

#### Methods

| Name       | Type signature       | Description                                                                                        |
| ---------- | -------------------- | -------------------------------------------------------------------------------------------------- |
| | | |

#### Events

|Name|Description|Cancelable|Parameters|
|--|--|--|--|
|  |  |  |  |

#### Slots

| Name      | Description                                                                                                 |
| --------- | ----------------------------------------------------------------------------------------------------------- |
| | |

#### CSS parts

| Name | Description                                  |
| ---- | -------------------------------------------- |
| | |

#### CSS variables

| Name             | Description                                                                                              |
| ---------------- | -------------------------------------------------------------------------------------------------------- |
| | |

## IgcChatInputComponent
 * A chat input component for composing and sending messages in a chat interface.
 * Includes support for file attachments.

#### Properties

| Property       | Attribute        | Reflected | Property Type                      | Default | Description     |
| -------------- | ---------------- | --------- | ---------------------------------- | ------- | -------------------------------------------------------|
| | | | | | |

#### Methods

| Name       | Type signature       | Description                                                                                        |
| ---------- | -------------------- | -------------------------------------------------------------------------------------------------- |
| | | |

#### Events

|Name|Description|Cancelable|Parameters|
|--|--|--|--|
|  |  |  |  |

#### Slots

| Name      | Description                                                                                                 |
| --------- | ----------------------------------------------------------------------------------------------------------- |
| | |

#### CSS parts

| Name | Description                                  |
| ---- | -------------------------------------------- |
| | |

#### CSS variables

| Name             | Description                                                                                              |
| ---------------- | -------------------------------------------------------------------------------------------------------- |
| | |

## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**

##### Rendering & Initialization
- Verify that the component renders without errors.
- Verify that the chat is displayed correctly and behaves as expected depending on the defined options.
- Verify that an empty message list shows the appropriate empty state or nothing.

##### User identity
- Verify that sent messages are displayed as the current user's messages.
- Verify the component handles gracefully setting the `user` to undefined.

##### Message handling
- Load the component with a list of messages and verify they render correctly.
- Verify messages align based on the sender (left for other users, right for the current one).
- Verify message-created event is emitted with correct payload on clicking the send button.
- Verify message-created event is emitted with correct payload on pressing the "Enter" key.
- Append a new message and verify the component auto-scrolls if scrollBottom is true.

##### Message display
- Verify that one's own messages appear on the right.
- Verify incoming messages appear on the left.
- Verify messages with special characters render correctly.
- Verify long messages wrap & scroll correctly.
- Verify that the draft message is displayed correctly in the input area.

##### Suggestions
- Verify the suggestions are rendered correctly.
- Verify message-created event is emitted on clicking a suggestion.

##### Composing indicator
- Verify that the composing indicator is rendered correctly (e.g., "Alice is typing...").

##### Attachments
- Enable attachments and verify that an attachment button is visible.
- Simulate clicking the attachment button and check file selection dialog appears.
- Upload a mock file and verify it shows in the message preview and/or fires an event.

##### States
- Set disabled=true and verify input and send button are disabled.
- Verify send button is disabled while the message input is empty.
- Rapidly send multiple messages and verify that throttling/debouncing works properly.

##### Accessibility
- Verify all interactive elements have accessible labels (e.g., aria-label).
- Navigate using keyboard and ensure focus moves correctly.
- Screen reader reads the latest message when added.

**Automation - Planned features**

##### User identity
- Verify the user can be changed at runtime & reflected correctly in the UI.

##### Emoji and reactions
- Enable emoji picker and verify that it's visible and functional.
- Enable reactions and verify that clicking a message displays reaction options.
- Verify that selecting a reaction emits a reaction-add event.

## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**

> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>
> **Specify all referenced external sources**
