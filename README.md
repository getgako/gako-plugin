# Gako

Gako is a cold email service for small firms. Tell your agent what you sell and who you want as clients, and it sets Gako up with you.

## What it does

- Shows you your business brief, with where each line came from, before anything is saved.
- Adds the people you never want emailed, drafts a campaign, and shows you a sample email.
- Tells you how your campaigns are going, and why something is not sending.
- Rewords an email that has not gone, or marks it "Don't send", when you ask.

It can never send or approve an email, start a campaign, spend money or delete anything. You do that on getgako.com.

## Install

**Gemini CLI:** `gemini extensions install https://github.com/getgako/gako-plugin`

**Antigravity:** run `agy mcp add gako https://getgako.com/mcp` in a terminal. Then start `agy`, type `/mcp`, pick gako and choose Authenticate.

**Cursor:** add this to `.cursor/mcp.json` in your home folder, then sign in from Customize in the sidebar:

```json
{
  "mcpServers": {
    "gako": {
      "url": "https://getgako.com/mcp",
      "auth": { "CLIENT_ID": "gako-for-cursor", "scopes": ["gako:read", "gako:setup"] }
    }
  }
}
```

**Hermes:** add this to `config.yaml`, then sign in when it asks:

```yaml
mcp_servers:
  gako:
    url: "https://getgako.com/mcp"
    auth: oauth
```

Your browser opens Gako. Make an account or log in, pick what your agent may do, and press Allow. Then say: "Set me up on Gako."

## What it reads

Your campaigns, leads, emails and replies, once you allow it. What it reads goes to your agent. Remove it at any time under Connected agents on getgako.com.

This repository holds settings only. The client IDs in it are public names, not secrets, and nothing in it runs on your computer.

Privacy: https://getgako.com/privacy. Help: lin@getgako.com.
