# Version-control discovery, choice, and setup

Apply this workflow during the initial project agreement for swe, swe-scan, and swe-goal. Reuse the project's known setup or prior answer; do not repeat the adoption question on every task or goal iteration. Revisit it when the project, team policy, available tools, or user's preference changes.

## Establish the current state

Distinguish a project using version control from a machine merely having a client installed. Use read-only local inspection of the scoped folder, its relevant ancestors, and available working-copy metadata. When possible, confirm the root and status with the installed client's documented local commands. A new or untracked file can already belong inside an existing repository's scope; it is not a reason to initialize a nested repository.

Check for installed CLI tools through the host's executable lookup, such as `Get-Command` on PowerShell or `command -v` in a compatible shell. Candidates include Git (`git`), Subversion (`svn`), Mercurial (`hg`), Fossil (`fossil`), and other CLI tools identified by the project. Confirm availability with harmless documented version or help commands when necessary. Do not scan for GUI clients, install packages to perform discovery, contact remotes to detect local state, or claim a command is installed merely because it was mentioned in a document.

A failed executable lookup means the CLI is unavailable on the current PATH or in this session; it does not prove the software is absent from the machine. If the user already has the client, help locate its executable or correct the shell setup before suggesting installation. Do not search the whole machine or change global settings automatically.

If inspection or execution is unavailable, explain that the state is unknown and ask the user; do not report that version control is absent. If metadata exists but its client is missing, help restore access to that workflow rather than proposing a replacement. If systems overlap or a parent repository's intended scope is unclear, ask before creating or migrating anything.

## Give team preferences priority

**An existing team preference takes priority over agent preference, tool popularity, and which CLI happens to be installed.** Read the project's instructions and known agreements; ask if the team choice is unknown. Recommend the team's system first, even if its CLI needs installation. Do not default to Git when the team uses SVN, Mercurial, Fossil, or another system.

Preserve an existing repository and workflow. Do not initialize a competing system, migrate history, or change the team's policy as part of onboarding. If the user asks for an exception, explain the conflict and resolve it through the project's agreed authority and decision process before acting.

## Recommend adoption when absent

If no version control covers the project, give a short introduction in ordinary language. Explain that it records a history of edits, supports comparison and recovery of recorded versions, and helps coordinate shared work. Ask whether the user wants to use it. Adoption is optional: a decline does not block otherwise authorized work or waive swe's separate standards gate.

Build a choice list from the actual discovery results. Put an existing team choice first even if its CLI needs installation:

- Each detected CLI, labelled with the tool name and "installed". Put the team's preference first when available and explain its priority.
- **Use the team's system** when its CLI is unavailable; name the system and explain that locating, configuring, or installing its client is needed.
- **Help me choose** for guided selection and setup assistance.
- **Install another tool** for a named alternative and installation help.
- **Continue without version control** to decline and proceed.

Show short, factual tradeoffs relevant to the confirmed needs, not an exhaustive product comparison. If no CLI is available in the session, report that limitation and retain guided choice, client setup or installation help, and decline. Use a host question interface if available, or a numbered choice list in chat otherwise. Do not label an unavailable client as an installed option.

For **Help me choose**, first honor any team choice. If none exists, ask only unanswered questions that affect selection: solo or shared work, existing server or hosting compatibility, offline needs, and operational constraints. Compare suitable CLI options against those answers. Explain the recommendation and guide the user into setup assistance after they choose. Do not stop at naming a tool, and do not treat this option as permission to install, initialize, or commit automatically.

Useful primary references for tool-specific guidance: [Git](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control), [Subversion](https://subversion.apache.org/quick-start), [Mercurial](https://www.mercurial-scm.org/guide), and [Fossil](https://fossil-scm.org/home/doc/trunk/www/quickstart.wiki). Verify the installed version's commands before setup; do not assume every system uses Git's repository or commit model.

## Assist with setup

Confirm the selected tool, project root, existing repository or server, file scope, exclusions, and the user's requested setup actions. For a team workflow, join its existing repository rather than creating an unrelated one. For a system with a central repository, establish where that repository lives before proposing import or checkout commands.

Provide a concrete setup plan, then perform authorized local setup or give the corresponding instructions if execution is unavailable. Obtain authorization to install software if it has not already been given. Explain any identity or configuration changes and prefer project-scoped settings where supported. Preserve existing files and history; do not overwrite the working folder during checkout or silently include unrelated paths.

Before the first commit, import, check-in, or equivalent operation, show the exact included files and exclusions for review and obtain explicit approval. Some systems record directly to a shared server, so do not describe that action as a local-only save. Use the chosen tool's documented staging, ignore, status, and commit equivalents. Tool selection or "Help me choose" alone is not approval of this first recorded change.

Creating hosted repositories, publishing, pushing, or sending changes to a server requires the user's actual authorization. Do not assume GitHub, a remote provider, or a public/private setting.

Record the selected workflow or decline with the other project agreements in their user-chosen location. Keep setup notes out of code comments. Do not keep prompting after a decline or silently broaden the coding standard with task-specific setup history.

## Keep scans and goals within scope

A scan remains read-only unless the user explicitly expands it to setup work. It can explain and plan setup while awaiting that authorization. If a requested revision comparison cannot exist without version control, ask for a supplied baseline or a revised scope; never fabricate history.

A goal can use agreed files, snapshots, and its persistent run record without version control. Do not initialize a repository solely to obtain iteration history. Neither a scan nor a goal deducts points solely for declining adoption unless the agreed rubric explicitly makes version control a requirement.
