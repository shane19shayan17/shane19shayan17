# Customization Guide

## Change your identity

At the top of `README.md`, update:
- Display name and headline.
- Email address.
- GitHub username in every service URL if your username ever changes.

The current profile is configured for `shane19shayan17`.

## Add social links

Add real LinkedIn, website, or other professional URLs beside the email and GitHub badges. Do not add a link until you have verified it.

## Feature real projects

Replace the TODO entries in `featured --projects` with your actual repositories. A useful project entry answers:
1. What does it do?
2. Which technologies does it use?
3. What did you personally build or contribute?

Example structure (replace the sample values):

```markdown
- [Project name](https://github.com/your-user/your-repo) — One sentence describing the engineering problem and your contribution.
```

## Change the theme

The current palette is:
- Deep background: `#090014`
- Purple: `#9b5de5`
- Pink: `#f15bb5`
- Cyan: `#00d9ff`
- Light text: `#c9d1d9`

Edit `assets/hero.svg` to change the banner's colors, text, circuit paths, or animation timing.

## Maintain the contribution snake

The workflow runs daily, on pushes to `main`, and when manually triggered. If you rename the default branch, update the `main` entry in `.github/workflows/snake.yml`.

The generated images are published to the `output` branch. Do not delete that branch unless you intend to regenerate it through Actions.

## Troubleshooting

| Symptom | Likely reason | What to check |
|---|---|---|
| Hero image is broken | Asset path or branch mismatch | Confirm `assets/hero.svg` is on `main` |
| Snake image is broken | Workflow has not run or failed | Check Actions and the `output` branch |
| Stats cards are unavailable | External service outage or rate limit | Wait and refresh; the services are independent |
| Typing text does not load | External SVG service unavailable | Check the readme-typing-svg service |
| Some technology icons are missing | Icon provider does not support that identifier | Remove the missing identifier or use a shields.io badge |

## Keep it credible

Only list technologies you have used or are actively learning. Keep competition claims accurate, and link to public project evidence when possible.
