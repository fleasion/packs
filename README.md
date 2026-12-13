# Fleasion community packs

The community pack gallery on <https://fleasion.github.io/packs/>. The website reads this repository every time it builds, so a change merged here shows up on the site.

| Folder | What's in it |
| --- | --- |
| `packs/<id>.json` | One file per pack: title, game, creator, config link, description. Packs with `"inApp": true` are the presets built into Fleasion. |
| `screenshots/<id>.webp` | The preview image for a pack, 1600×900. |
| `scripts/add-pack.mjs` | The bot that checks submissions and writes the files above. |

## Submitting a pack

Use the **[Submit a pack](https://github.com/fleasion/packs/issues/new?template=submit-pack.yml)** form. A bot checks the config link (must be JSON on GitHub) and the screenshot within a few minutes and comments with the result. If something needs fixing, edit the issue and it checks again.

## Reviewing packs

Anyone with triage access or above on this repository can approve packs, without needing access to the website repository.

1. Submissions that pass the checks get the `awaiting-review` label.
2. Look at the config and screenshot, then add the `approved` label.
3. The bot checks the pack again, commits it to `main` and closes the issue. The site picks it up within about 15 minutes.

Editing an issue removes `approved`, so changes are always reviewed again. To take a pack down, set `"hidden": true` in its JSON file. Reports come in through the **Report a pack** form.

### Instant site updates (optional)

Add a repository secret named `SITE_DEPLOY_TOKEN`: a fine-grained token with **Contents: read and write** on `fleasion/fleasion.github.io` only. The bot then rebuilds the site straight after publishing, instead of waiting for the website's next check.
