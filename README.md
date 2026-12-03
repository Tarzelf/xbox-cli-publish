![xbox-cli-publish](assets/banner.png)

# xbox-cli-publish

A skill for AI agents. It shows an agent how to use the [Xbox CLI](https://github.com/xbox/cli) to prepare a game for a private playtest, and where a person still has to step in.

## What it does

The agent follows `SKILL.md` in order:

1. Install the Xbox CLI.
2. Sign in with a Microsoft account that already has a Partner Center seller.
3. Create a sandbox and a game, if they do not exist yet.
4. Check whether an uploaded package is ready for a playtest.
5. Create a private playtest and, with your yes, publish it to invited players.

A private playtest can go to up to 10,000 players and does not need certification.

## What it does not do

The CLI cannot finish a Microsoft Store release. These steps stay in a browser or in the Game Development Kit:

- Partner enrollment and agreements
- Building, packaging, and uploading the game (`makepkg`)
- Age ratings
- Store listing, pricing, and certification

The skill marks those steps so the agent stops and hands them to you.

## Use it

```sh
mkdir -p ~/.agents/skills/xbox-cli-publish
cp SKILL.md ~/.agents/skills/xbox-cli-publish/SKILL.md
```

Then ask your agent to set up an Xbox playtest.

The agent will not publish, submit, or create a game unless you say yes.

## Links

- [Xbox CLI](https://github.com/xbox/cli)
- [Xbox CLI docs](https://docs.xbox.com/tools/xbox-cli)

## License

MIT
