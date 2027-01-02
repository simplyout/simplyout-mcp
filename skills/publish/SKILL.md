---
name: publish
description: Publish a website, chat artifact or small Node.js app with SimplyOut and return its link. Use when the user asks to publish, host, deploy or share a page or app they made in this conversation.
---

# Publish with SimplyOut

1. Call `check_connection`. If it names a problem, tell the user its fix and stop.
2. For a new page or app call `publish_artifact` with its files; for a Claude artifact or ChatGPT canvas call `publish_chat_artifact`. For an app that exists already, find it with `list_applications` and call `update_artifact`.
3. Call `open_preview` and give the user the preview link. Say that it is a preview.
4. Go live only when the user asks: call `go_live_artifact`. If it goes live, give the user the live link. If it answers with a publish review, tell the user what the review says and how to confirm it, then wait: only a person can confirm. Never guess a confirmation code.
5. Never ask for passwords, PINs or keys in the chat. The user enters them in SimplyOut.
