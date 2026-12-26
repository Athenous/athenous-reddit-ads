# Athenous for Reddit Ads

Reddit ads: account review, community targeting and ad copy that fits the community. Paste your exports and get a short answer first, then the evidence behind it. No account is needed.

Athenous is independent of Reddit. Reddit does not make, sponsor or endorse this plugin.

## What you can ask

- "Audit my Reddit ads."
- "Which subreddits fit my product?"
- "Write a Reddit ad people will not hate."

## Skills

| Skill | What you get |
| --- | --- |
| `reddit-ads-account-review` | Which communities pay, and three next steps |
| `reddit-ads-community-targeting` | A list of communities to test, avoid and exclude |
| `reddit-ads-ad-copy` | Honest ads in the tone of the community |

## What you need

Reddit Ads Manager exports (CSV or pasted tables). Each skill lists the columns it uses. Remove names, emails and phone numbers of people before you paste a file.

The skills read and write text. They do not change your ads, budgets or website.

## Install

In Claude, open Plugins and search for "Athenous". In Claude Code:

```
/plugin marketplace add Athenous/athenous-reddit-ads
/plugin install athenous-reddit-ads@athenous-reddit-ads
```

## Connect Athenous (optional)

The plugin includes the hosted Athenous connector at `https://mcp.athenous.io/mcp`. It stays off until you sign in and choose one workspace. There is no API key to paste.

- **Reads:** with it, a skill can read the campaigns and results already synced to your workspace instead of an export. This needs an API, Pro, Agency or Enterprise plan.
- **Does not read:** community results, comments on the ads, pixel events. For these you still need an export.
- **Other tools:** all Athenous plugins share one connector, so it has more tools than this plugin uses. After you approve a preview, some can save drafts, notes and research. On API, Agency and Enterprise plans, one can publish a Meta campaign, which can start ad spend, only after a person approves that exact campaign in Athenous. No skill in this plugin saves or publishes anything.

Without a connection, the plugin sends nothing to Athenous. It has no scripts and no tracking.

## Links

- [Athenous](https://athenous.io/skills/?utm_source=github&utm_medium=repository&utm_campaign=athenous-reddit-ads)
- [Connector documentation](https://developers.athenous.io/mcp)
- [Privacy policy](https://athenous.io/privacy-policy/)
- [Support](https://athenous.io/contact/)

## License

The text of this plugin is licensed under [CC BY 4.0](LICENSE). You may use and adapt it, also for paid work, if you credit Athenous. The license does not cover the Athenous name and icon. Other product names belong to their owners.
