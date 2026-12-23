# Browser task list

A JavaScript task list that saves tasks and completion state in local storage. Tasks stay in the current browser profile.

[Open demo](https://to-do-listbyfilimon.netlify.app/)

## Run locally

Run `python3 -m http.server 8091 --bind 127.0.0.1` in the project folder and open [localhost:8091](http://localhost:8091/).

## Try it

Add a task and reload. The test task survived a reload in Chromium. Try marking it complete, then deleting it. Use a dedicated origin because the app enumerates storage keys.
