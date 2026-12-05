# Shot Pattern Intelligence

Shot Pattern Intelligence connects Claude to the golf data you record in the Shot Pattern app: your rounds, every
shot, strokes gained against a benchmark for your level, your club distances and your launch monitor sessions.
Coaches can read the players on their Coach Center roster: anyone who shares their player ID with the coach, from an
adult taking lessons to a high school player under 18. A coach can read and compare, never change, import or delete a
player's data; the privacy policy's "Young players and school teams" section says how young players' data is used.
This plugin adds the Shot Pattern Intelligence connector and six skills that tell Claude which tools to call, in what
order, and how to write up what they print.

## Skills

| Skill | Ask something like |
|---|---|
| `full-game-review` | "Review my game", "Where am I losing strokes?", "What should I work on?" |
| `lesson-prep` | "I have a lesson tomorrow", "Prep me for my lesson with Sam" |
| `team-report` | "How's my team doing?", "Compare my varsity players" |
| `progress-check` | "Am I getting better?", "Has my putting improved since my lesson?" |
| `bag-map-report` | "Create a bag mapping report", "Do I have gaps in my bag?" |
| `style-report` | "Make me a PDF", "Turn this into slides", "Printable report for my coach" |

Each skill loads when your question matches it, or call one by name, for example
`/shot-pattern-intelligence:full-game-review`. Every tool still works without the skills.

## Connect

1. Install the plugin. It points Claude at `https://mcp.shotpattern.app/mcp`; there is no API key to set.
2. The first time Claude calls a Shot Pattern tool, sign in with your Shot Pattern account (OAuth). In Claude Code,
   run `/mcp` and choose `shot-pattern-intelligence` to sign in.
3. Ask a question about your game.

You need a Shot Pattern account with rounds recorded in the app. Disconnect at any time from your Claude settings;
see the [help article](https://shotpattern.app/help/disconnect-shot-pattern-intelligence).

## Links

- [Guide: what each tool does and how to read it](https://shotpattern.app/intelligence/guide)
- [Privacy policy](https://shotpattern.app/privacy-policy)
- [Terms of use](https://shotpattern.app/terms-of-use)
- [Support](https://shotpattern.app/support), or email support@shotpattern.app

## Licence

The skill text and report template in this repository are under the MIT licence (see `LICENSE`). The Shot Pattern
service, its server and your data are not covered by it.
