# Runner dashboard

A live view of the GitHub Actions runners for `gebertjm/PWA-App`: each local and cloud runner's status, its current job, the jobs waiting, and 7 days of job history.

Open it at <https://gebertjm.github.io/runner-dashboard/>.

## Connect

The page needs a fine-grained GitHub token for the `PWA-App` repository with two read-only permissions: **Actions** and **Administration**. GitHub treats the runner list as a repository setting, which is why Administration is needed. The page links to a token form with both filled in.

- The token stays in your browser. The page sends it only to `api.github.com`, and its Content Security Policy blocks requests to anywhere else.
- **Disconnect** removes the token and saved jobs from that browser. To cancel the token itself, delete it in your GitHub settings.
- Sites under `gebertjm.github.io` share browser storage. Don't publish code you don't trust there, because it could read the token.

## How it works

`index.html` is the whole site: no build step and no outside code. While it's open, it checks GitHub every 15 seconds when jobs are active and every 30 seconds otherwise. It stops while the tab is hidden.

GitHub doesn't list its own cloud runners, so their status comes from recent jobs.
