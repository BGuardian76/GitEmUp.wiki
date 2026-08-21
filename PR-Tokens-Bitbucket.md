# Bitbucket — Creating a PR Token

Bitbucket uses **App Passwords** instead of personal access tokens. An App Password is always tied to your Bitbucket username, and GitEmUp will ask for both.

---

## Creating an App Password

1. Sign in to **bitbucket.org**
2. Click your avatar in the bottom-left → **Personal settings**
3. In the left sidebar under **Security**, click **App passwords**
4. Click **Create app password**
5. Give it a label (e.g. `GitEmUp`)
6. Under permissions, enable:
   - **Repositories → Read** (required for git auth and reading repo metadata)
   - **Pull requests → Write** (covers listing, creating, merging, and commenting)
7. Click **Create** and copy the generated password immediately (Bitbucket only shows it once)

---

## Entering the Credentials in GitEmUp

Bitbucket App Passwords always require your **Bitbucket username** alongside the password:

- **Username**: your Bitbucket account username (visible in your profile URL: `bitbucket.org/{username}`)
- **Password**: the App Password you just created

Enter both in the GitEmUp credential dialog for this repository.

> Do **not** use your Bitbucket account password. Bitbucket has disabled plain-password authentication over HTTPS. Only App Passwords work.

---

## Scope Summary

| Permission | Why it's needed |
|---|---|
| Repositories: Read | Allows git fetch/pull and reading repo info |
| Pull requests: Write | Allows listing, creating, merging, and commenting on PRs |

Approval data (who approved a PR) is included in the pull request response — no additional scope is needed for that.

---

## Verifying the Token

After entering the credentials in GitEmUp, go to **Settings → Auth → Check PR access** to confirm they work before opening the PR window.
