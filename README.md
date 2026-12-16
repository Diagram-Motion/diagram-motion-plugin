# Diagram Motion for Claude

Design architecture diagrams that look like the real stack, and animate how they behave step by step: a request, a login, a failover, an autoscale. Claude builds in the diagram you have open in the [Diagram Motion](https://diagram-motion.dev) app, and you watch it draw.

## Install

In Claude Code:

```
/plugin install diagram-motion --marketplace Diagram-Motion/diagram-motion-plugin
```

Then run `/mcp` and sign in to Diagram Motion with your email.

## What you need

- A Diagram Motion account (free, sign in with your email).
- The Diagram Motion desktop app or the web app at [app.diagram-motion.dev](https://app.diagram-motion.dev), signed in with the same email and open on a diagram while Claude works.

## What is in it

- **A skill** (`skills/design`) that tells Claude how to ask for a brief, build a diagram, check it and write scenarios.
- **A connector** to `https://mcp.diagram-motion.dev/mcp`, Diagram Motion's online MCP server. Claude signs you in to it with OAuth the first time.

## What it sends where

The plugin runs nothing on your computer. Claude calls the connector at `https://mcp.diagram-motion.dev/mcp`, which runs the diagram tools and asks your signed-in Diagram Motion app (or browser tab) for the diagram over its own connection. The diagram is not stored on Diagram Motion's servers. The connector keeps the location of the diagram Claude is working on, which page, and counts of requests for rate limits. Claude sees the diagram content its tools return. Vendor icon packs are downloaded from the vendor only after you agree to the vendor's terms in the chat. Details: [privacy](https://diagram-motion.dev/privacy).

You can remove Claude's access at any time in the app: Account, AI apps with access, Remove.

## Without an account

The desktop app works without signing in. Its Connect panel installs a local version of this plugin that runs the same tools on your computer instead of the connector.

## Help

[Docs](https://diagram-motion.dev/docs) · [Support](https://diagram-motion.dev/support) · [Terms](https://diagram-motion.dev/terms)
