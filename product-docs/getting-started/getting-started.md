# Getting started

## 1. Start

Launch  server by executing:

```plaintext
npx @faiezhares/source-code-highlighter@latest -- --root src/ --port 4000
```

This command starts a local web server and WebSocket server. The first serves the application interface HTML. The second returns JSON responses to the requests triggered by your interactions.

The starting page will be shown in the message that follows the command execution:

```plaintext
[@faiezhares/source-code-highlighter]:  [init]
[@faiezhares/source-code-highlighter]:  Storage file path: [...]
[@faiezhares/source-code-highlighter]:  [ON]

===========================================
New version available!

Please upgrade to the latest version for new features and bug fixes.
Check our upgrade guide at: [...]
===========================================

[@faiezhares/source-code-highlighter]: Start here: http://localhost:8080/
```

## 2. Open a file

Start by opening a file.

You can either type its name directly or navigate through your configured root directory structure.



## 3. Create a note

As you move between files, select relevant code blocks and attach notes to them.



## 4. Focus on a note

Click any note from the notes list to revisit it.

The corresponding file view will open with the selected code block highlighted, along with its surrounding structural context.



## 5. Open token usages

Click on any token in the file view to see where it’s used. A list of semantic and literal usages will appear.



## 6. Open usage context

Select a usage from the list to open it in its file context.

You can continue your exploration by clicking on a token in the opened view.

