# Why are they mad?

Drag the face to show how mad they seem, say what happened, then swipe through the possible reasons. You also get a message to send.

## Run it

Needs Node 20 or later. There is nothing to install or build.

```sh
ANTHROPIC_API_KEY=your-key npm start
```

Then open http://localhost:3000. Without a key the app still works, but shows general reasons from a built-in list.

## Settings

| Variable | What it does | Default |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | Turns on answers from Claude. Never commit it. | off |
| `MODEL` | Claude model to use | `claude-sonnet-5-6` |
| `PER_HOUR` | Requests allowed per visitor each hour | 15 |
| `PER_DAY` | Requests allowed for everyone each day | 100 |

The limits reset when the server restarts, so also set a spend limit in the Claude Console.

## Privacy

What you write goes through this server to the Claude API. The server doesn't save or log it. The page loads its font from Google Fonts.
