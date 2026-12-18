# Coder AI

https://www.devconsole.org/coder-ai

A chat assistant for code: explain an error, write a function, review a snippet or talk through a design.

## Using it

- Type a question, or pick one of the starter prompts.
- Before your first question there may be a quick check that you're a person.
- While an answer is arriving you can **stop** it. Afterwards you can **regenerate** it, **edit** your message and ask again, or copy code blocks.
- Conversations are listed in the history panel, with search. Export one as Markdown or JSON.

## History

Your **20 newest chats** are kept in your browser, each for **7 days after its last message**. Older chats are removed automatically, so export a chat as Markdown or JSON if you want to keep it longer. History stays in that browser: another browser, a private window or clearing site data starts empty.

## Sharing a chat

1. Open the chat and press the **Share** button (the link icon) above the conversation.
2. Read the note. If the chat looks like it contains a token, key or password, a warning names what it found. Delete those messages or start a new chat without them, unless it's only a test value. The button then reads **Create link anyway**.
3. Press **Create and copy link**. The link is copied, and you can copy it again from the same dialog.

What to know:

- **Anyone with the link can read the whole chat for 7 days.** After that the link stops working and the stored copy is deleted.
- The chat is encrypted in your browser before it's saved. The key is only in the link, after the `#`, so DevConsole can't read the chat.
- The link shows the chat as it was when you shared it. To include messages you add later, open Share and press **Share again**; the old link stops working.
- Press **Stop sharing** in the same dialog to remove the shared copy at once. Deleting or clearing the chat also stops sharing it.
- Shared chats have a link icon in the history panel.
- One network address can create up to 100 share links a day, and a very long chat may be too large to share. Export it instead.

### Opening a shared chat

A shared link opens the chat on the Coder AI page with a **Shared chat** banner that says until when the link works. It isn't added to your history. Ask a follow-up to continue it as your own chat, or press **Save** (the disk icon above the conversation) to keep a copy. **Close** goes back to your own chats.

If the link has expired or its owner stopped sharing it, the page says that the shared chat has expired or was removed. If the link was cut off when it was copied, ask for the whole link.

## Limits

- A message can be up to 8,000 characters.
- Only the recent part of a long conversation is sent along with a new question (up to 20 messages and about 24,000 characters). Start a new conversation when you change topic, and restate important details if a chat has grown long.

## Privacy and accuracy

Your prompts are sent to an AI service to produce the reply, so **don't include passwords, keys, customer data or code you aren't allowed to share**. The [Text Redactor](https://www.devconsole.org/tools/text-redactor) can help mask them first. History is kept in your browser. A chat you share is stored, encrypted, on DevConsole's Coder AI service for 7 days; see [Privacy](privacy.md).

Answers can be wrong. Read and test code before using it.

## Better answers

Say the language and version, paste the exact error message, show the smallest code that reproduces the problem and say what you expected to happen.
