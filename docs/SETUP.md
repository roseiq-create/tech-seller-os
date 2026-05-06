# Setup Guide
## Tech Seller OS · Installation and Configuration

This guide takes you from zero to a running Tech Seller OS in under 60 minutes.

---

## What You Need Before Starting

- A computer running macOS, Windows 10/11, or Linux
- An Anthropic account with an active Claude subscription (claude.ai/pro or higher)
- Node.js version 18 or higher
- Git
- VS Code (recommended) or any text editor

**Check Node.js:** Open a terminal and run `node --version`. If you see
`v18.x.x` or higher, you are good. If not, install from nodejs.org.

**Check Git:** Run `git --version`. If not installed, install from git-scm.com.

---

## Step 1 — Install Claude Code (5 minutes)

Claude Code is the agentic tool that runs Tech Seller OS. It reads your
file system, calls the Claude API, and executes multi-agent workflows.

```bash
# Install Claude Code globally
npm install -g @anthropic-ai/claude-code

# Verify installation
claude --version
```

On first run, Claude Code will open a browser window to authenticate
with your Anthropic account. Complete the authentication, then return
to the terminal.

**Windows users:** Run these commands in PowerShell or Windows Terminal.
If you encounter permission errors, run PowerShell as Administrator.

**macOS users:** If you see a permissions error, run:
```bash
sudo npm install -g @anthropic-ai/claude-code
```

---

## Step 2 — Install VS Code (optional but recommended, 5 minutes)

VS Code is the best editor for working with Tech Seller OS files because
it has excellent YAML support, markdown preview, and integrates with
Claude Code directly.

Download from code.visualstudio.com and install.

**Recommended VS Code extensions:**
- **YAML** (Red Hat) — syntax highlighting and validation for YAML files
- **Markdown All in One** — preview and editing for markdown files
- **Mermaid Preview** — renders Mermaid diagrams inline in VS Code

Install extensions via the Extensions panel (Ctrl+Shift+X / Cmd+Shift+X).

---

## Step 3 — Clone the Repository (2 minutes)

```bash
# Clone to your preferred location
git clone https://github.com/roseiq/tech-seller-os
cd tech-seller-os
```

You now have the complete Tech Seller OS file system on your machine.

**Open in VS Code:**
```bash
code .
```

Take a moment to look at the file structure. The key files are:
- `CLAUDE.md` — the Orchestrator (do not modify yet)
- `memory/seller/` — where your identity and portfolio will live
- `memory/clients/` — where your client records will live
- `prompts/` — the nine specialist agent prompts

---

## Step 4 — Launch Claude Code (2 minutes)

From inside the `tech-seller-os` directory:

```bash
claude
```

Claude Code opens in your terminal. It automatically reads `CLAUDE.md`
and initializes as Tech Seller OS.

You should see:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TECH SELLER OS
Version 1.0 · Ready
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

It looks like this is your first session. Let's get your OS configured.
```

If you do not see this, make sure you ran `claude` from inside the
`tech-seller-os` directory, not from a parent directory.

---

## Step 5 — Configure Your Seller Identity (15 minutes)

This is the most important setup step. The quality of your Seller Identity
directly determines the quality of every agent output.

### 5a — Open the identity template

In VS Code, open `stack/layer-1-identity/SELLER-IDENTITY.md` to see
the full template with instructions.

Then open `memory/seller/IDENTITY.md` — this is where you fill in your
actual identity. In Claude Code, you can ask it to open the template:

```
Open the seller identity template and help me fill in my IDENTITY.md
```

Claude Code will read the template and guide you through each section.

### 5b — Fill in each section honestly

The sections that matter most:

**Technical depth** — be specific about where you have genuine hands-on
experience. "I know cloud" is not useful. "I have architected and operated
Kubernetes workloads in AWS including designing the network topology and
IAM structure for a 500-node production cluster" is useful. The OS cannot
fabricate credibility you do not have, and it should not try.

**What I am still building** — the honest gaps. The Devil's Advocate uses
this to avoid inventing expertise in areas you have acknowledged are developing.

**Operating principles** — the non-negotiable rules. The six defaults are
a strong foundation. Add your own specific principles based on how you work.

### 5c — Save and verify

After filling in `memory/seller/IDENTITY.md`, ask Claude Code:
```
Read my IDENTITY.md and tell me what the OS now knows about me.
```

This verifies the file is readable and the content makes sense.

---

## Step 6 — Configure Your Solution Portfolio (15 minutes)

Open `memory/seller/profile.yaml` in VS Code.

### 6a — Review and customize maturity dimensions

The six default dimensions are in the `maturity_dimensions` section.
Review them against your portfolio focus:

- Do all six apply to your typical client conversations?
- Are there dimensions you would want to add (platform engineering, data governance, observability)?
- Should any be renamed to better match how your clients talk about these areas?

Edit the dimensions now. Save the file. The Orchestrator will use your
updated set for all assessments from this point.

### 6b — Add your portfolio solutions

For each solution in your portfolio, complete one entry in the `portfolio`
section. The fields that most affect output quality:

**capabilities** — write this as you would explain it to a peer engineer.
If you would not say it that way in a technical conversation, rewrite it.

**fit_signals** — reference specific landscape characteristics or maturity
score patterns. Vague fit signals produce vague portfolio alignment.

**fit_antipatterns** — the honest version of when not to pitch this. This
protects your credibility more than any feature list.

**sources** — add the URLs for product documentation and reference
architectures. You will run `ingest [url]` later to populate the details.

### 6c — Ingest portfolio sources

For each URL you added to the portfolio sources, run:
```
ingest [url]
```

The Researcher will fetch the content and surface suggestions for
updating your portfolio entries. Review and accept the relevant ones.

---

## Step 7 — Create Your First Client Record (10 minutes)

### 7a — Copy the template

```bash
# From the tech-seller-os directory
cp -r memory/clients/_template memory/clients/[your-client-slug]
```

Use a lowercase hyphenated slug — e.g. `first-heartland`, `acme-financial`,
`metro-health`. The slug is how you reference the client in shortcuts.

### 7b — Fill in account.yaml

Open `memory/clients/[slug]/account.yaml` and fill in:
- Client name and industry
- Set `tier: 1` to start (you can upgrade later)
- Primary contact name and title
- Current relationship status and momentum

### 7c — Decide on the tier

If this is an active technical engagement with meaningful landscape
intelligence available, upgrade to Tier 2:

```bash
# In account.yaml
tier: 2
```

Then copy the context templates from `stack/layer-2-context/` into
your client folder and fill them in. The context files are where
most of the useful pre-meeting intelligence comes from.

### 7d — Add initial signals

If you have an annual report, earnings call transcript, or any
document about this client, ingest it:

```
ingest [url or file path] for [client-slug]
```

The Researcher will extract signals and surface them for your review.

---

## Step 8 — Run Your First Ritual (2 minutes)

With your first client configured, run the Pre-Meeting Cockpit:

```
pre [client-slug]
```

Even with limited data, this will show you the system working. The
quality of the output will be proportional to the quality of your
Working Memory — which is why the setup steps matter.

If the output feels generic, that is useful feedback: your client
record needs more signals. Run `ingest` on available documents and
add more observations from your knowledge of the client.

---

## Step 9 — Try the Example Client (optional but recommended)

The repository includes a fully populated example client — First Heartland
Bank — in `docs/examples/example-client/`. This shows what a mature
Tier 2 client record looks like and gives you a reference for how
detailed the context files should be.

To run the Pre-Meeting Cockpit on the example client:

```bash
# Copy example into active clients
cp -r docs/examples/example-client memory/clients/first-heartland
```

Then:
```
pre first-heartland
```

This gives you a concrete sense of output quality when the Working Memory
is well-populated. Use it as a target for your own client records.

---

## Daily Workflow After Setup

Once configured, your daily workflow is:

**Before a customer meeting:**
```
pre [client-slug]
```
Read the brief and the Devil's Advocate critique. Modify one thing.
Walk in.

**After a customer meeting (within 30 minutes):**
```
post [client-slug]
```
Answer six questions. Review Coach scores and follow-up draft.
Confirm memory updates.

**Friday afternoon:**
```
weekly
```
Review cross-client patterns and Coach weekly summary.

---

## Troubleshooting

**"CLAUDE.md not found" or Claude Code not initializing as Tech Seller OS**  
Make sure you are running `claude` from inside the `tech-seller-os` directory,
not from a parent directory. Claude Code reads CLAUDE.md from the current directory.

**"Client not found" when running a shortcut**  
The client slug you typed does not match any folder in `memory/clients/`.
Run `help` to see the list of current client folders.

**Output feels generic despite having filled in client files**  
Check that the client's `account.yaml` has `tier: 2` set and that the
context files (context-stakeholders.md, context-client-strategy.md) have
been filled in beyond the template placeholders. Generic input produces
generic output.

**Claude Code asks for file permission on first use**  
Approve the request. Claude Code needs permission to read and write files
in the tech-seller-os directory for the memory system to work.

**"Portfolio product name detected in client-facing output"**  
The portfolio firewall caught a product name. The Orchestrator will
not return the output until you regenerate with capability language.
This is the system working correctly.

**Mermaid diagrams not rendering in VS Code**  
Install the "Mermaid Preview" extension. With the extension installed,
open the diagram file and press Ctrl+Shift+P / Cmd+Shift+P, then
search for "Mermaid: Open Preview".

---

## Keeping the System Current

**Update portfolio knowledge:**
Run `ingest [url]` on your product documentation sources monthly.

**Update Claude Code:**
```bash
npm update -g @anthropic-ai/claude-code
```

**Update the Tech Seller OS repository:**
```bash
git pull origin main
```

Note: `git pull` will update the prompts and stack files but will
not overwrite your `memory/` folder, which is where your personal
data lives. Your Working Memory is safe.

If you have customized any files in `prompts/` or `stack/`, review
the git diff before merging to ensure your customizations are preserved.

---

*Tech Seller OS · Open Source · CC BY-NC-SA 4.0 · info@roseiq.co*
