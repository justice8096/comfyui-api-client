# ComfyUI API Client

A Claude skill for writing code that drives a ComfyUI server: queue a workflow, follow its progress, and download the images.

It is a set of instructions for Claude. It holds no program and loads no package. Claude writes the client code into your project.

This is an independent project. It is not affiliated with or endorsed by ComfyUI.

## What it covers

- The HTTP requests: queue, history, view, upload, queue status, interrupt.
- Progress over the WebSocket, or by polling.
- The usual sequence, from queue to download.
- Safety rules: timeouts, error replies, safe file names.

## How to use it

Ask Claude, for example: "write a TypeScript function that queues this workflow on my ComfyUI server and saves the images".

## Data and privacy

- The skill collects nothing and sends nothing.
- Claude writes code that calls the server you name. Claude does not make those calls itself.
- Your Claude conversation is covered by Anthropic's privacy policy: https://www.anthropic.com/legal/privacy

## Licence

CC0-1.0. See `LICENSE`.
