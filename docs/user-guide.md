# InkScribe User & Collaborator Guide

Welcome to InkScribe! This guide explains how to use the features of the InkScribe collaborative editor to create documents, format text, share access with other collaborators, and track real-time cursor presence.

---

## 1. Registering & Logging In

When you first open the application (typically at `http://localhost:5173` locally):
1. **Sign Up**: If you do not have an account, click the **Sign Up** tab, enter your Name, Email, and Password, and click Register.
2. **Log In**: If you have an account, enter your Email and Password under the **Login** tab.
3. Upon logging in, you will be taken to your personal workspace.

---

## 2. Managing Documents

### Creating a Document
In the left-hand sidebar, click the **"New Document"** button (or the plus icon), enter a title for your document, and press Enter/Create. The document will load automatically in the main editor pane.

### Opening a Document
All documents owned by you or shared with you are listed in the sidebar under "My Documents" and "Shared with Me". Click on any document to load its workspace.

### Renaming a Document
As an owner or editor, click the document title input in the top header, edit the name, and click outside the input (or press Tab/Enter) to save the new title.

---

## 3. Formatting Text (Rich Text Editor)

InkScribe features a modern block-based editor. Use the toolbar at the top of the editor pane to format your text:
- **Bold**: Make text bold.
- **Italic**: Italicize text.
- **Strikethrough**: Strike through text.
- **Code Block**: Insert inline code snippets or code blocks.
- **Headings**: Format text as Heading 1, 2, or 3.
- **Lists**: Format text as Bullet Lists or Ordered (Numbered) Lists.
- **Blockquote**: Highlight text as a quote.
- **Undo / Redo**: Revert or re-apply edits.

---

## 4. Collaborative Editing & Presence

InkScribe is designed for seamless teamwork. When multiple users open the same document:

### A. Real-Time Synchronization
Edits made by any collaborator synchronize instantly (under 100ms latency) without conflicts, using Conflict-Free Replicated Data Types (CRDTs).

### B. Colored Cursor Tracking
Each collaborator is assigned a unique name and color. You will see colored cursor handles in the text displaying the exact position where other users are currently highlighting or editing text.

### C. Active Collaborators list
The top header displays the initials or avatar blocks of all users currently viewing or editing the document. Hovering over their avatars reveals their names.

---

## 5. Sharing & Permissions

You can configure sharing permissions for your documents by clicking the **"Share"** button in the document list next to your document:
1. Enter the email address of the collaborator you want to invite.
2. Select a permission role:
   - **Viewer**: Read-only access. The user can open the document and see live edits, but cannot type, format, edit, or rename the document.
   - **Editor**: Full read-write access. The user can edit the document body and change the title.
3. Click **"Share"**. The document will instantly appear in the invitee's sidebar under "Shared with Me".
