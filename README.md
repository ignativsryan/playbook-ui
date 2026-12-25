# BlackBerry PlayBook UI for Codex

> **All credit for the original guidelines goes to Research In Motion Limited (RIM).** This unofficial Codex skill is an AI-assisted extraction and paraphrase. The repository owner’s contribution is limited to converting the material into skill format and claims no authorship of the guidelines.

Use `playbook-ui` to plan a PlayBook tablet interface, review a screenshot against the 2012 guidance, or check launcher icon dimensions. The [skill](SKILL.md) includes page references and distinguishes historical PlayBook behavior from adaptations for other devices.

## Install

Run these commands in a terminal for a user-level installation. If you already have a folder named `playbook-ui` there, inspect it before updating.

```sh
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/ignativsryan/playbook-ui.git "${CODEX_HOME:-$HOME/.codex}/skills/playbook-ui"
```

Start a new Codex session and try this prompt with a screenshot attached.

> Use $playbook-ui to review this tablet screen. Check touch targets, type sizes and navigation. Cite the relevant pages and flag anything you cannot measure.

## Source and disclaimer

Research In Motion Limited. *BlackBerry PlayBook Tablet UI Guidelines*, version 2.1. October 30, 2012. Document ID `SWD-20121030095059822`.

The original publication and illustrations are © 2012 Research In Motion Limited. All rights reserved. BlackBerry and PlayBook are trademarks of their respective owners. This project is independent and has no affiliation with or endorsement from RIM or BlackBerry.

The AI-assisted summary may contain errors or omissions. Consult the original publication for authoritative details. The PDF and artwork are excluded from this repository. If you have a copy, you can place it locally at `references/playbook-2.1.pdf` for visual comparisons.
