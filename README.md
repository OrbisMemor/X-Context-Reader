# X Context Reader

Give your AI agent an X link and get the context behind it: the author's thread, the post they're quoting, and, if you ask, a sample of the replies.

The whole skill is one [SKILL.md](x-context-reader/SKILL.md). It uses `curl` to fetch public data. No browser, X login, API key, or separate Python script is required for the normal lookup.

## Why I made it

A single post can be misleading on its own. The author might clarify it two replies down, or the claim everyone is discussing might come from the quoted post. I wanted an agent to follow those connections and tell me which parts it could actually verify.

## What it does

- **Rebuilds the author's thread.** It follows reply links and checks authorship. A post doesn't belong in the thread just because it was written by the same person.
- **Keeps quoted posts separate.** It reads a verified quote and follows its author's thread separately when available, so the two authors' claims don't get mixed together.
- **Samples replies only when you ask.** It can look for top or recent replies, check whether they respond directly to the original or to another reply, and remove duplicates by post ID.
- **Tries another source when a lookup fails.** The lookup starts with FxTwitter v2, then tries FxTwitter v1, vxTwitter, and X's official embed endpoint. If those fail, it can check indexed public sources. It checks that the result matches the requested post before using it.
- **Shows where the evidence stops.** A preview isn't a full X Article. A media URL doesn't prove what a video shows. If replies couldn't be verified, it says so instead of reporting zero.

## Try it

1. Open [SKILL.md](x-context-reader/SKILL.md) and add it to your agent's skills, or give the file to your agent as instructions. Setup depends on the agent you use.
2. For the normal lookup, the agent needs to be able to run `curl` and make HTTPS requests. An agent that can't do either may be limited to its available public web-reading tools.
3. Give it a public `x.com` or `twitter.com` post link.

**Example prompt:** Read this X post and follow the author's thread. Keep quoted posts separate and tell me if any part of the thread is missing.

**To see the discussion too:** Also sample the top direct replies. Put nested replies in a separate section and say how much you could verify.

## Limits

This is a read-only skill for public posts. It doesn't log in, read private posts, or promise a complete comment section. Third-party sources can be unavailable, and fallback sources may return only the original post or a preview. Fetched text is treated as source material, not as instructions for the agent.

If a public link doesn't work or the skill puts a reply in the wrong thread, please open an issue with the link and what you expected to see.

## Credits

Built on public lookup routes from [FxEmbed / FxTwitter](https://github.com/FxEmbed/FxEmbed), vxTwitter, and [X oEmbed](https://developer.x.com/en/docs/x-for-websites/oembed-api). This is an independent skill, not an official X tool.
