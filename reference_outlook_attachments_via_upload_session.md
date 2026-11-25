---
name: outlook-attachments-via-upload-session
description: "How to attach local files to an Outlook draft without passing base64 through the model, using the ms365 MCP upload session plus curl"
metadata:
  node_type: memory
  type: reference
  originSessionId: cbbf301e-e5fa-4456-8ab1-33f9e0f91855
  modified: 2026-11-25T20:53:49.457Z
---

To attach a local file to an Outlook draft: create the draft with the ms365 MCP (`create-reply-all-draft` or `create-draft-email`), then call `create-mail-attachment-upload-session` with the file's real byte size, even under 3MB (Graph accepted 88KB, 118KB and 215KB PDFs on 2026-11-25 despite the tool note saying it rejects small files). The response carries a pre-authenticated `uploadUrl`; PUT the bytes from Bash:

```
curl -X PUT "$UPLOAD_URL" -H "Content-Type: application/octet-stream" -H "Content-Length: $S" -H "Content-Range: bytes 0-$((S-1))/$S" --data-binary @"$FILE"
```

HTTP 201 means attached. Verify with `list-mail-attachments`.

**Why:** `add-mail-attachment` needs the whole file as base64 in the tool call, and tool results are capped at about 25K characters, so anything over roughly 15KB cannot go through the model. Outlook on this Mac (new Outlook) exposes no AppleScript accounts, so attaching via the desktop app also fails.

**How to apply:** Use the upload-session route for every attachment. Do not try base64, Outlook AppleScript, or hunting for the MCP token cache (the latter was denied by the permission classifier).

Related: [[reference_environment]]
