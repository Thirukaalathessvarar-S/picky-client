# picky-client

A Claude Code skill that audits a website like a picky client: a demanding shopper who paid for a high-converting store and says, harshly and honestly, where it loses sales. The bar is Nykaa, Sugar, boAt and Apple, not Amazon.

It ships with reference screenshots: real mistakes from the Supple audit (red boxes) next to the same moment done well on Sugar, boAt and Apple, so the auditor can see the standard instead of guessing it.

## What's inside

```
picky-client/
├── README.md
└── skill/ui-auditing/            the Claude Code skill
    ├── SKILL.md                  how to audit, what to look for, what to deliver
    └── references/
        ├── README.md             each mistake paired with its good example, one line each
        ├── mistakes/             Supple audit screenshots, problem marked in red
        └── good/                 Sugar, boAt and Apple public pages, desktop and 500px phone
```

The references sit inside the skill folder, so they travel with the skill when you copy it.

## Use in Claude Code

Install once (this replaces an older `ui-auditing` skill with this version):

```bash
git clone https://github.com/Thirukaalathessvarar-S/picky-client.git
cp -r picky-client/skill/ui-auditing ~/.claude/skills/
```

On Windows (PowerShell):

```powershell
git clone https://github.com/Thirukaalathessvarar-S/picky-client.git
Copy-Item -Recurse -Force picky-client\skill\ui-auditing $HOME\.claude\skills\
```

Before each test round, pull the latest and copy again:

```bash
cd picky-client && git pull && cp -r skill/ui-auditing ~/.claude/skills/
```

Then ask Claude Code for a UI audit, browser QA or a client-style review of a site. The skill tells it to open `references/README.md` and compare every page against the pairs.
