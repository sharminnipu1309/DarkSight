# DarkSight

**DarkSight is a Manifest V3 Chrome extension for detecting potentially deceptive interface patterns and providing user-facing countermeasures, alongside browser-level ad and tracker filtering.**

[Chrome Web Store listing](https://chromewebstore.google.com/detail/darksight/mnnemhahgmgloihobklbafgkjalkhddj) · [Source repository](https://github.com/sharminnipu1309/DarkSight)

## Overview

DarkSight is a research-driven CSE capstone project. It examines how potentially manipulative interface elements can be identified while browsing and how users can be given clearer ways to interpret or respond to them. The extension combines page/DOM analysis, heuristic checks, AI-assisted analysis options, and browser filtering rules.

Detection results are indicative, not definitive: false positives and false negatives are possible, and a warning should not be treated as proof of intent by a website.

## Main capabilities

- **Page analysis:** examines webpage content and interface elements using the extension's implemented analysis pipeline.
- **Countermeasure modes:** includes Highlight & Explain, Hide Deception, and Switch/Fair UI options in the extension interface.
- **AI configuration:** includes support paths for local Ollama and the configured cloud inference endpoint. Review the privacy policy and provider terms before enabling remote inference.
- **Browser filtering:** uses Chrome Declarative Net Request rules and page-level scripts for ad and tracker filtering.
- **YouTube page script:** includes a dedicated script for YouTube pages.

## Technology

- Chrome Extension Manifest V3
- JavaScript, HTML, CSS and JSON
- DOM and heuristic analysis
- AI-assisted inference options
- Declarative Net Request (DNR) rules

## Installation

### Chrome Web Store

Install from the [DarkSight Chrome Web Store listing](https://chromewebstore.google.com/detail/darksight/mnnemhahgmgloihobklbafgkjalkhddj).

### Load from source

1. Download or clone this repository.
2. Open `chrome://extensions` in Chrome.
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the repository root folder containing `manifest.json`.

## Repository structure

| Path | Purpose |
|---|---|
| `manifest.json` | Extension version, permissions, scripts and ruleset declarations. |
| `background.js` | Background service worker. |
| `content.js`, `prompt.js` | Page analysis and prompt/classification support. |
| `popup.html`, `popup.js`, `popup.css` | Extension popup interface. |
| `auth.html`, `auth.js` | Authentication-related interface components. |
| `adblocker.js`, `adblock.css` | Page-level filtering behavior and styles. |
| `rules.json`, `adblock_rules.json`, `rulesets/` | Declarative network filtering rules. |
| `web_accessible_resources/` | Resources declared for extension page access. |
| `logo/` | Extension icons. |
| `PRIVACY_POLICY.md` | Project privacy documentation. |

## AI and privacy considerations

The manifest permits communication with local Ollama endpoints and the configured cloud inference endpoint. Local inference and remote inference have different data-handling implications. Review `PRIVACY_POLICY.md`, the selected provider's privacy terms, and the extension settings before enabling AI features. The extension also requests broad website access to perform its page-level functions; review the manifest permissions before installation.

## Development

The repository includes a PowerShell packaging script (`package.ps1`). The `package.json` currently does not define an automated test suite; do not assume tests have passed unless they have been run separately.

## Research context

The project is informed by academic work on dark patterns and user-facing countermeasures, including research associated with Mathur et al. and related HCI/detection studies. Detailed research materials are maintained separately and are not included in this source-only update bundle.

## Limitations

- Detection coverage depends on website structure and the available analysis signals.
- Classification may produce false positives or miss deceptive patterns.
- Countermeasures may alter page presentation or behavior on some websites.
- AI behavior, availability and data handling depend on the selected inference provider.

## License and third-party resources

The repository includes an ISC license file. Bundled filtering lists, scripts, and other third-party resources may have their own licenses or attribution requirements; retain the applicable notices when redistributing them.

## Acknowledgements

DarkSight is a collaborative project. Preserve the existing Git history and contributor attribution when incorporating these files.
