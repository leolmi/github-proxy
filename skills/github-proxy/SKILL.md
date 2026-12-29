---
name: github-proxy
description: Land a git patch on a GitHub branch through a github-proxy server (MCP tool `apply_patch`), without cloning the target repository or pushing from the local machine. Use when the user asks to apply, ship or push a patch or diff to a GitHub repo via github-proxy, or when local `git push` is not available and a github-proxy MCP server is connected. Not for pull requests, force pushes or history rewrites.
license: MIT
---

# github-proxy

`apply_patch` clones the target branch, runs `git apply --3way`, commits and **pushes directly to that branch**. There is no pull request and no undo step.

## Requirements

- A running [github-proxy](https://github.com/leolmi/github-proxy) instance, connected as an MCP server with the user's PAT in the `Authorization` header. If `apply_patch` is not available, point the user to the project README; do not work around it.
- For the upload flow only: `GITHUB_PROXY_URL` (e.g. `https://my-proxy.example.com`) and `GITHUB_PROXY_PAT` set by the user in the environment.

Never ask the user to paste the PAT in chat, never print it, and never look for it in configuration files. If the variables are not set, use an inline patch or ask the user to set them.

## Workflow

### 1. Get the patch

Use the user's patch as is, if they have one. Otherwise generate it against the remote branch, writing it outside the working tree:

```sh
git fetch origin
git diff --merge-base origin/<branch> -M --output=<temp-dir>/change.patch
```

- `--output` avoids shell redirection, which in Windows PowerShell 5.1 changes the encoding and corrupts the patch.
- Untracked files are not included. Run `git add -N <file>` first on those that belong to the change.
- Binary files are not officially supported.

Read the patch: it must contain only the intended changes, and no secrets.

### 2. Confirm the push

Unless the user has already named the repository and branch and asked for the push, show them the `owner/name:branch`, the files touched and the commit message, and wait for a yes.

### 3. Send it

**Small patch (up to a few KB)**: pass it inline.

```json
{
  "coordinate": "owner/name:branch",
  "patch": "diff --git a/file b/file\n...",
  "commit_message": "Fix typo in README"
}
```

**Larger patch**: upload it, so that it is not re-emitted as a tool argument.

```sh
curl -sS -X POST "$GITHUB_PROXY_URL/uploads" \
  -H "Authorization: Bearer $GITHUB_PROXY_PAT" \
  --data-binary @<temp-dir>/change.patch
```

In PowerShell use `curl.exe`, `$env:GITHUB_PROXY_URL` and `$env:GITHUB_PROXY_PAT`, on a single line.

Then call `apply_patch` with the returned `id` as `patch_id` in place of `patch`. Provide exactly one of the two. The id is single-use and expires after about 10 minutes: every new attempt needs a new upload.

`author_name` and `author_email` are optional and only work as a pair; by default the author is the owner of the PAT.

### 4. Handle the outcome

| Outcome | Meaning | What to do |
|---|---|---|
| `Patch applied` | Commit pushed | Give the user the commit URL |
| `Patch needs manual review` | Conflicts; nothing committed or pushed | Do not resend the same patch. Show the reason and offer to regenerate it against the current branch tip |
| Any other error | Clone, commit or push failed | Show the details. Check the coordinate, the branch and the PAT permission (`Contents: Read & Write`) |

If the call times out, the push may still have happened: check the latest commit on the branch before trying again.

## More detail

The connected server exposes its full guide as the MCP resource `github-proxy://skill.md`, also at `/skill.md` on the proxy host.
