# Modern Glass for Dashy

Two themes for [Dashy](https://github.com/Lissy93/dashy): **Modern Glass Dark** and **Modern Glass Light**. Frosted glass cards, a teal accent, soft background glows, and matching glass tiles behind every app icon.

![Modern Glass Dark: a Dashy page with a clock, app tiles and a news feed on dark frosted glass cards](docs/dark.jpg)

![Modern Glass Light: the same page on white frosted glass cards](docs/light.jpg)

*Made-up example dashboard. The icons come from Dashy's usual icon sources and belong to their projects.*

## Install

There is nothing to download. Add these lines to the `appConfig` part of your Dashy config file (`conf.yml`):

```yaml
appConfig:
  theme: Modern Glass Dark
  cssThemes:
    - Modern Glass Dark
    - Modern Glass Light
  externalStyleSheet:
    - https://cdn.jsdelivr.net/gh/Dkane00/dashy-modern-glass@1.0.0/modern-glass.css
```

If you already have an `appConfig` section, add the lines to it instead of making a second one. If you already use `cssThemes` or `externalStyleSheet`, add these entries to your lists.

Then reload the page. **Still seeing your old theme?** Your browser remembers the last one you picked. Click the wrench at the top right and choose Modern Glass Dark or Light from the Theme list.

### Or keep the file on your own server

The lines above load the theme from jsDelivr, a free public file host, so each browser that opens your dashboard contacts it. To avoid that:

1. Download [`modern-glass.css`](modern-glass.css) and put it in the folder you mount as Dashy's `/app/user-data`, next to `conf.yml`.
2. Use `- /modern-glass.css` as the `externalStyleSheet` entry.

If you mount only `conf.yml` and not the whole folder, add a line for this file under `volumes:` in your compose file, then recreate the container:

```yaml
      - ./modern-glass.css:/app/user-data/modern-glass.css
```

## Update or remove

- **Update:** change the version number in the address, or download the file again.
- **Remove:** delete the lines you added and pick another theme from the wrench menu.

## Change the colors

The colors are named at the top of `modern-glass.css`. To change a few without editing the file, use Dashy's `customCss` setting:

```yaml
appConfig:
  customCss: "html[data-theme='Modern Glass Dark'] body { --mg-accent: #f2a65a; }"
```

`--mg-accent` is the accent color, and `--mg-glow-1`, `-2` and `-3` are the background glows.

## Good to know

- **Tested** with Dashy 4.10.10 in Firefox and Microsoft Edge, and with Dashy 4.7.0 in Edge, at desktop and phone sizes. Other versions may need small fixes.
- **Needs a browser from 2024 or later**, because it uses newer CSS features.
- **Icon size:** every app icon sits on the same size tile, so Dashy's item size setting changes less than usual.
- **Status checks:** a service that is down shows an "Offline" label instead of a red dot.
- **News feeds** show the headline and two lines, and scroll inside the card.
- Works well beside the [Solar data panel for Dashy](https://github.com/Dkane00/dashy-solar-panel).

## Credits and license

Copyright (c) 2026 David Kane W6MZT. Written with help from Claude (Anthropic).

Licensed under the MIT License; see [LICENSE](LICENSE). The look borrows ideas from [shadcn/ui](https://ui.shadcn.com) and Beautiful UI, both MIT licensed. Headings use Audiowide, a font that comes with Dashy.
