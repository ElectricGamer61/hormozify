# Installing Hormozify

Two ways to install, depending on how you use Claude. Pick the one that matches you.

---

## Option A - Claude app or claude.ai (easiest, no coding)

1. Download **[hormozify.skill](https://github.com/ElectricGamer61/hormozify/releases/latest/download/hormozify.skill)**. It's also on the [Releases page](https://github.com/ElectricGamer61/hormozify/releases).
2. Open the **Claude app** (desktop) or **claude.ai**.
3. Drag `hormozify.skill` into a chat, then click **Save skill**. If there's no Save button, go to **Settings**, find the **Skills** section, and upload the file there.
4. Make sure Claude can use the web (web search or fetch turned on), so it can read the links you give it.
5. Start a new chat and type `hormozify https://example.com`.

> The `.skill` file is a zipped copy of the `hormozify/` folder. You don't need to unzip it.

---

## Option B - Claude Code (terminal)

**Windows (PowerShell):**

```powershell
git clone https://github.com/ElectricGamer61/hormozify.git
Copy-Item -Recurse -Force hormozify\hormozify "$env:USERPROFILE\.claude\skills\"
```

**macOS / Linux:**

```bash
git clone https://github.com/ElectricGamer61/hormozify.git
mkdir -p ~/.claude/skills && cp -R hormozify/hormozify ~/.claude/skills/
```

Claude Code picks up skills from `~/.claude/skills/` the next time it starts. Copy the inner `hormozify/` folder (the one with `SKILL.md` in it), not the whole repo.

To update later: `git pull` in the cloned folder, then run the copy command again.

---

## Check it works

Start a new chat (or a new Claude Code session) and try each mode:

| Type | You should get |
|---|---|
| `hormozify https://example.com` | Claude reads the site and writes a "Growth Rebuild" report |
| `rate the offer on https://example.com` | A scored audit report for that one area |
| `coach me on my business` | Claude asks you one question about your business, then the next |

In Claude Code you can also type `/hormozify` followed by your request.

---

## Make the reports yours

Open `BRAND.md` inside the installed `hormozify` folder and fill in your name or company, website, email and brand color. Reports put them on the cover and in the footer. Set `Attribution` to `off` if you don't want the books named in client reports.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Claude doesn't use the skill | Check the install step, start a new chat, and say *"use the hormozify skill"* in your message. |
| It says it can't open the website | Turn on web access in Claude, or paste the page text or screenshots instead. |
| A report says something on the site is missing that you can see | Some sites load parts with JavaScript (booking calendars, forms, reviews). Reports mark those "verify in a browser". Tell Claude what's there and it will update the report. |
| Coach mode dumps a wall of advice | Tell it *"one question at a time"*. |
| Coach mode asks about churn or CAC when you have no business yet | Say you have no customers yet; it switches to the first-customers playbook. |
