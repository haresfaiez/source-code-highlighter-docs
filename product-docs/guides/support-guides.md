# Support guides

This tool is an npm package. Checkout npx guide for common issues.

## Upgrade guide

When a new version is released, you either get notified by the npm command the next time you launch the them, or you get a notification in the app telling you to upgrade.

The npm registry handles the upgrade. All you need to do is to make sure you’re starting the latest available release by having the tag `@latest` in your command.

If the upgrade fails, delete the npm package globally. Checkout the next section for how to delete the package or the notes lists.

## Troubleshooting

##### Disconnected backend

You might get a full screen black with a message indicating a connection error (Websocket server not reachable).

Usually, an unexpected error happened that caused the Websocket to crash.

This tool tries to automatically restart the server when such event occurs. If the restarts also fail, let us know.

##### Delete the package globally

Checkout npm documentation for moe details.

##### Delete all the notes lists

This tool stores the notes list locally, usually under `$HOME/`. You can see the exact path of the JSON file used to store the notes of the current session in the message shown during server start.

You can reset the state of the current project by deleting that file.

You can also inspect the file and try to tweak it and make it valid.

##### Report a dysfunction

If you encounter a bug or a non-expected behaviour, write to us at email or send us a message here.
