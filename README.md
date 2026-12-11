# HyperFrames skills

All 21 HyperFrames skills (version 0.8.61, by HeyGen, Apache 2.0) in one place, for Claude Code and Codex.

## Install on a new computer

Needs `gh` signed in to this GitHub account (the repo is private).

```bash
gh repo clone isolatedshubh-byte/hyperframes-skills /tmp/hf-skills
mkdir -p ~/.agents/skills ~/.claude/skills
cp -R /tmp/hf-skills/skills/* ~/.agents/skills/   # Codex
cp -R /tmp/hf-skills/skills/* ~/.claude/skills/   # Claude Code
```

One skill only: copy just that folder, for example `skills/slideshow`.

Restart Codex or Claude Code afterwards.

## Skills

Core: hyperframes, hyperframes-core, hyperframes-cli, hyperframes-studio, hyperframes-registry, hyperframes-animation, hyperframes-keyframes, hyperframes-creative, hyperframes-audio, media-use

Video types: general-video, product-launch-video, faceless-explainer, motion-graphics, slideshow, music-to-video, pr-to-video, talking-head-recut, embedded-captions

Import: figma, remotion-to-hyperframes

Source: https://github.com/heygen-com/hyperframes (see LICENSE).
