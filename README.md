<div align="center">

# Onyx for VS Code

**Near black, neutral greys, one soft blue.**

A dark theme made from the Onyx palette of my desktop ([dotfiles](https://github.com/sami999khan999/dotfiles)): the editor, the terminal and the rest of VS Code in the same colours as the bar, the panels and the terminal around it.

![VS Code](https://img.shields.io/badge/VS_Code-theme-1a1b26?style=for-the-badge&logo=visualstudiocode&logoColor=7dcfff&labelColor=292e42) ![Dark](https://img.shields.io/badge/dark-near_black-0a0a0a?style=for-the-badge&labelColor=292e42) ![Version](https://img.shields.io/badge/version-0.1.0-6b8fe0?style=for-the-badge&labelColor=292e42)

[**Features**](#features) &nbsp;·&nbsp; [**Getting started**](#getting-started) &nbsp;·&nbsp; [**How it works**](#how-it-works) &nbsp;·&nbsp; [**Development**](#development)

</div>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Features</h3>
<p align="center">Grey everywhere, so a colour always means something.</p>

<table>
  <tr>
    <td width="33%" align="center" valign="top"><b>Near-black backgrounds</b><br><sub>The side bars and the editor are almost one surface, split by 1px neutral borders.</sub></td>
    <td width="33%" align="center" valign="top"><b>One soft blue</b><br><sub>A single accent for focus, the active tab, buttons and badges.</sub></td>
    <td width="33%" align="center" valign="top"><b>No stray colours</b><br><sub>Over 900 colour keys are set, so VS Code's own blues and teals never show through.</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><b>Clear syntax</b><br><sub>Violet keywords, blue functions, green strings, cyan types, amber constants, orange numbers.</sub></td>
    <td align="center" valign="top"><b>Matching terminal</b><br><sub>ANSI colours that match the desktop's kitty theme.</sub></td>
    <td align="center" valign="top"><b>Semantic highlighting</b><br><sub>Types, parameters and properties coloured by what they are, not just how they look.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Getting started</h3>
<p align="center">Download the packaged theme from the latest release, install it, then pick it.</p>

```sh
curl -LO https://github.com/sami999khan999/onyx-vscode-theme/releases/download/v0.1.0/onyx-theme-0.1.0.vsix
code --install-extension onyx-theme-0.1.0.vsix
# then Ctrl+K Ctrl+T → Onyx
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">How it works</h3>
<p align="center">The palette: every role and its colour.</p>

<p align="center"><img src="https://img.shields.io/badge/side_bars-%23080808-080808?style=for-the-badge&labelColor=292e42" alt="side bars #080808"> <img src="https://img.shields.io/badge/editor-%230a0a0a-0a0a0a?style=for-the-badge&labelColor=292e42" alt="editor #0a0a0a"> <img src="https://img.shields.io/badge/line-%231d1d1d-1d1d1d?style=for-the-badge&labelColor=292e42" alt="line #1d1d1d"> <img src="https://img.shields.io/badge/selection-%23272727-272727?style=for-the-badge&labelColor=292e42" alt="selection #272727"> <img src="https://img.shields.io/badge/borders-%23323232-323232?style=for-the-badge&labelColor=292e42" alt="borders #323232"> <img src="https://img.shields.io/badge/muted-%23a1a1a1-a1a1a1?style=for-the-badge&labelColor=292e42" alt="muted #a1a1a1"></p>
<p align="center"><img src="https://img.shields.io/badge/text-%23e5e5e5-e5e5e5?style=for-the-badge&labelColor=292e42" alt="text #e5e5e5"> <img src="https://img.shields.io/badge/subtext-%23c8c8c8-c8c8c8?style=for-the-badge&labelColor=292e42" alt="subtext #c8c8c8"> <img src="https://img.shields.io/badge/comments-%23808080-808080?style=for-the-badge&labelColor=292e42" alt="comments #808080"> <img src="https://img.shields.io/badge/accent-%237c9ce0-7c9ce0?style=for-the-badge&labelColor=292e42" alt="accent #7c9ce0"> <img src="https://img.shields.io/badge/alert-%23ff6467-ff6467?style=for-the-badge&labelColor=292e42" alt="alert #ff6467"> <img src="https://img.shields.io/badge/green-%2300d492-00d492?style=for-the-badge&labelColor=292e42" alt="green #00d492"></p>
<p align="center"><img src="https://img.shields.io/badge/amber-%23ffb900-ffb900?style=for-the-badge&labelColor=292e42" alt="amber #ffb900"> <img src="https://img.shields.io/badge/orange-%23ff8904-ff8904?style=for-the-badge&labelColor=292e42" alt="orange #ff8904"> <img src="https://img.shields.io/badge/blue-%2382b0ee-82b0ee?style=for-the-badge&labelColor=292e42" alt="blue #82b0ee"> <img src="https://img.shields.io/badge/violet-%23c27aff-c27aff?style=for-the-badge&labelColor=292e42" alt="violet #c27aff"> <img src="https://img.shields.io/badge/cyan-%2300d3f2-00d3f2?style=for-the-badge&labelColor=292e42" alt="cyan #00d3f2"> <img src="https://img.shields.io/badge/teal-%2346ecd5-46ecd5?style=for-the-badge&labelColor=292e42" alt="teal #46ecd5"></p>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Development</h3>
<p align="center">One JSON file; GitHub Actions builds every push, and a version tag publishes a release.</p>

```sh
npm run package      # release/onyx-theme-<version>.vsix
code --install-extension release/onyx-theme-*.vsix
git tag v0.1.0 && git push origin v0.1.0      # the version in package.json: builds and publishes it
```

```
themes/onyx-color-theme.json   the whole theme: workbench, syntax, terminal
.github/workflows/release.yml     builds the .vsix, publishes it on a version tag
MARKETPLACE.md                    the readme inside the package
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Onyx for VS Code</h3>
<p align="center"><a href="#onyx-for-vs-code">Back to top</a> &nbsp;·&nbsp; <a href="CHANGELOG.md">Changelog</a> &nbsp;·&nbsp; <a href="https://github.com/sami999khan999/dotfiles">The desktop it matches</a></p>
<p align="center"><sub>Made by <a href="https://github.com/sami999khan999">sami999khan999</a> &nbsp;·&nbsp; <a href="LICENSE">MIT licence</a></sub></p>
