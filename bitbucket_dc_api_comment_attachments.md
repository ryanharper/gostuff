# Adding Attachments to Comments via Bitbucket Data Center REST API (v9.4.11)

In Bitbucket Data Center (including v9.4.11), adding an attachment to a comment is a **two-step process**:

1. Upload the file to the repository's attachments endpoint.
2. Embed the returned attachment URL into the comment body using Markdown.

---

## Step 1: Upload the Attachment to the Repository

Send a `POST` request with `multipart/form-data` to the repository's `/attachments` endpoint. You must include the `X-Atlassian-Token: no-check` header to bypass XSRF protection.

### Request

```bash
curl -X POST \
  -H "Authorization: Bearer YOUR_HTTP_ACCESS_TOKEN" \
  -H "X-Atlassian-Token: no-check" \
  -F "files=@/path/to/your/file.png" \
  "https://{baseurl}/rest/api/latest/projects/{projectKey}/repos/{repositorySlug}/attachments"
```

### Example Response (`200 OK`)

A successful upload returns JSON containing the attachment metadata and its download link (`links.attachment.href`):

```json
{
  "attachments": [
    {
      "id": "12345",
      "name": "file.png",
      "links": {
        "attachment": {
          "href": "https://{baseurl}/projects/{projectKey}/repos/{repositorySlug}/attachments/12345"
        }
      }
    }
  ]
}
```

---

## Step 2: Reference the Attachment in the Comment

Pass the `href` URL from Step 1 into the `text` field of your comment using standard Markdown:

* **Inline images:** `![alt text](url)`
* **General file links:** `[file.pdf](url)`

### Pull Request Comment

```bash
curl -X POST \
  -H "Authorization: Bearer YOUR_HTTP_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Here is the screenshot:\n\n![file.png](https://{baseurl}/projects/{projectKey}/repos/{repositorySlug}/attachments/12345)"
  }' \
  "https://{baseurl}/rest/api/latest/projects/{projectKey}/repos/{repositorySlug}/pull-requests/{pullRequestId}/comments"
```

### Commit Comment

Use the same JSON payload as above, but send the `POST` request to the commit comments endpoint:

```text
https://{baseurl}/rest/api/latest/projects/{projectKey}/repos/{repositorySlug}/commits/{commitId}/comments
```

---

## Key Notes

* **Form Field Name:** The multipart form field must be named `files` (plural). You can upload multiple files in a single request by passing multiple `-F "files=@..."` flags.
* **Authentication:** Both HTTP Access Tokens (`Authorization: Bearer <token>`) and Basic Auth (`-u username:password`) are supported.
* **Cleanup:** Because attachments are stored at the repository level rather than bound directly to a comment object, deleting a comment does not automatically delete the uploaded file. To delete an attachment separately, use:
  ```text
  DELETE /rest/api/latest/projects/{projectKey}/repos/{repositorySlug}/attachments/{attachmentId}
  ```