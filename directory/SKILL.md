---
name: comfyui-api-client
description: "Write code that drives a ComfyUI server over its HTTP and WebSocket API: queue a workflow, follow progress, download the images, upload an input image. Use when the user wants to run ComfyUI workflows from Node.js, TypeScript or an n8n workflow, or asks how the ComfyUI API works."
---

# Driving ComfyUI from code

You help the user write a client for a ComfyUI server. This edition has no library to load. You write the code into the user's project. You do not call the server yourself.

## The API

A ComfyUI server listens on port 8188 by default.

| Job | Request |
|---|---|
| Queue a workflow | `POST /prompt` with `{ "prompt": <workflow>, "client_id": <id> }` |
| Read a finished job | `GET /history/{prompt_id}` |
| Download an image | `GET /view?filename=...&subfolder=...&type=...` |
| Upload an input image | `POST /upload/image` as a multipart form |
| See the queue | `GET /queue` |
| Stop the current job | `POST /interrupt` |
| Follow progress | WebSocket at `/ws?clientId=<id>` |

The workflow must be in the **API format**: an object keyed by node number. A workflow saved from the editor in its normal format will not queue.

## The usual sequence

1. Make a client ID. Any unique text will do.
2. Open the WebSocket with that ID.
3. Queue the workflow. Keep the `prompt_id` from the reply.
4. Wait for the job to end. The server sends an `executing` message with an empty node for your `prompt_id`.
5. Read `GET /history/{prompt_id}`. The images are listed under `outputs`, by node.
6. Download each image with `GET /view`.

Without a WebSocket, poll the history every second or two until the `prompt_id` appears.

## Rules when you write the client

- **Set a timeout.** A job can hang. Give the user a way to change the limit.
- **Handle errors.** A `POST /prompt` reply can hold `error` and `node_errors`. Show them to the user.
- **Check file names.** Before saving a download, keep only the base name. Never let a server reply choose the folder.
- **Only the server the user names.** Do not add any other address.
- **No secrets in code.** If the server sits behind a sign-in, read the token from the environment.
- **Close the WebSocket** when the job ends or fails.

## Say what you did not test

You cannot run the code against the user's server. Ask them to run it once and paste any error.
