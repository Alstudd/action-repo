# Action Repository (`action-repo`)

This is the **dummy GitHub repository** that triggers the webhook via a GitHub Actions workflow.

Whenever you **push** or create / update / merge a **pull request**, the workflow posts a minimal JSON payload to your Flask webhook (`webhook-repo`), which then stores it in MongoDB and surfaces it in the UI.

## Events sent

The workflow normalises data into this shape:

```json
{
  "request_id": "<commit_sha_or_pr_id>",
  "author": "<github_username>",
  "action": "PUSH | PULL_REQUEST | MERGE",
  "from_branch": "<source_branch_or_empty>",
  "to_branch": "<target_branch>",
  "timestamp": "<UTC ISO-8601 string>"
}
```

## Setup steps

1. Create a new GitHub repo called **`action-repo`** in your account and push this folder to it.
2. Deploy / expose your Flask webhook endpoint (from `webhook-repo`) publicly, e.g.:
   - Use an ngrok tunnel while developing, or
   - Deploy the Flask app to a small VM / Render / Railway / etc.
3. In the **`action-repo`** GitHub repository:
   - Go to **Settings → Secrets and variables → Actions → New repository secret**.
   - Add a secret named **`WEBHOOK_URL`** whose value is your public webhook URL, e.g. `https://xyz.ngrok.io/webhook/github`.
4. Push a commit or open a pull request.
   - The **`Notify Webhook`** workflow will run.
   - If the secret is configured correctly, the workflow sends a payload to your webhook.

Use the link to this GitHub repository as the **`action-repo`** URL in your submission.

