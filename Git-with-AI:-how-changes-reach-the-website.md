# Git with AI: how changes reach the website

*For everyone on the team, the first two sections are all a science reviewer needs.*

We are using Claude, but these are our general guidelines for agentic development. Our team develops code on a private test website using agentic tools and instructions in the [claude.md](https://github.com/HypatiaOrg/HySite/blob/main/CLAUDE.md) file. From this file, Claude knows how to work with git, but these instructions are for us humans, who might still be learning git. 

> [!TIP]
> Claude is very good at explaining git, so ask for help.

> [!TIP]
> A sandboxed agent can run many complex git commands for you.

> [!WARNING]
> Agents are never allowed to use your credentials, and you are responsible for pushing and pulling code to GitHub.

## The short version

You do not need to run git to take part. A change to the website passes through four hands:

1. **Someone asks** for a change (a GitHub issue, or a message to a maintainer).
2. **Claude makes it** on a side branch, tests it, and shows it on a private copy of the site.
3. **People review it**: the science team reads every word a visitor will see, and a maintainer reads the code.
4. **A maintainer merges and deploys it.** Claude never merges into `main` and never deploys.

```mermaid
flowchart TD
    A["A request<br/>(GitHub issue or a message)"] --> B["Claude works on a side branch<br/>claude/topic"]
    B --> C["Claude tests it on a private copy<br/>of the site (the test stack)"]
    C --> D{"Does the change alter<br/>what a visitor reads?"}
    D -- yes --> E["Review copy of the site:<br/>new text is highlighted"]
    D -- no --> F["Pull request on GitHub"]
    E --> G{"Science team:<br/>are the words right?"}
    G -- "change this" --> B
    G -- approved --> F
    F --> H{"Maintainer:<br/>is the code right?"}
    H -- "change this" --> B
    H -- approved --> I["Maintainer merges into main"]
    I --> J["The weekly job tests main<br/>and deploys it to hypatiacatalog.com"]

    classDef claude fill:#e8defa,stroke:#4e11b7,color:#000
    classDef people fill:#fff3c4,stroke:#b58900,color:#000
    classDef auto fill:#dff3e4,stroke:#2e8b57,color:#000
    class B,C,E claude
    class A,G,H,I,F people
    class J auto
```

Purple boxes are Claude's work, yellow ones are a person's, green is automatic.

## What a reviewer does

- **Reviewing words.** Open the review copy (a maintainer sends the address). A dark banner at the top
  explains the colors and links to every piece of new text. Yellow text is waiting for you; say "approved",
  or give the words you want instead. Your words are used exactly as you give them.
- **Reviewing on GitHub.** Open the pull request, read the description, and comment. "Files changed" shows
  every changed line; you can comment on a single line with the blue plus sign beside it.
- **You cannot break anything by reviewing.** Nothing reaches the website until a maintainer merges.

## The branches

A branch is a named line of work. Two kinds matter here.

| Branch | What it is | Who changes it |
|---|---|---|
| `main` | Both sites: hypatiacatalog.com and the redesigned site shown at new.hypatiacatalog.com | Maintainers only, by merging a reviewed pull request |
| `claude/<topic>` | One change in progress | Claude |

Since 2026-12-13 both sites live on `main` and share one API (see [The Two Frontends](https://github.com/HypatiaOrg/HySite/wiki/The-Two-Frontends)),
so a change is made once, for both sites, in one commit. Before that the redesigned site had a branch of its
own, `caleb/next`, and each change was made twice; that is why older branch names come in pairs, such as
`claude/api-help-link-main` and `claude/api-help-link`. `caleb/next` is retired.

```mermaid
flowchart LR
    M1["main<br/>(the live site)"] -- "a branch is made" --> P["claude/issue-56<br/>(the pull request's branch)"]
    P -- "one small branch<br/>per change" --> T["claude/topic<br/>(a change and its test)"]
    T -- "merged back<br/>once it passes" --> P
    P -- "pull request,<br/>reviewed" --> M2["main<br/>(deployed)"]
```

Read it left to right: a branch leaves `main`, small topic branches join it one by one, and the whole
thing returns to `main` through one reviewed pull request.

## Where the work happens

```mermaid
flowchart LR
    S["The sandbox<br/>(Claude's workspace)"] -- "commits appear at once" --> M["The maintainer's computer"]
    M -- "git push" --> G["GitHub<br/>(pull requests, issues, wiki)"]
    G -- "git pull" --> M
    G -- "weekly job pulls main" --> V["The server<br/>hypatiacatalog.com"]
```

- Claude works in a sandbox on a maintainer's computer. It can commit, but it cannot push to GitHub: a
  person does every push.
- GitHub is where the team meets the work: issues, pull requests, this wiki.
- The server takes `main` from GitHub once a week, tests it, and deploys it only if the tests pass.

## For maintainers: the commands

Most days need only these.

| When | Command |
|---|---|
| See where you are | `git status` |
| Send a branch to GitHub | `git push origin <branch>` |
| Open a pull request | `gh pr create --base main --head <branch>` (or the green button on GitHub) |
| Bring `main` up to date after a merge on GitHub | `git checkout main` then `git pull --ff-only` |
| See what a branch adds to `main` | `git log --oneline main..<branch>` |

Two things that have surprised us:

- **`git pull` can rewrite a branch.** With `pull.rebase` switched on, pulling a branch that has unpushed
  merges replays its commits in a straight line and drops the merge commits. The content is unchanged, but
  the record of which topic branch each commit came from is gone. `git pull --ff-only` never rewrites
  anything: it either moves forward or stops and says why.
- **Push before you pull.** If the sandbox has made commits on a branch, push that branch first; then there
  is nothing local for a pull to rearrange.

## Words you will meet

- **Commit**: one saved change with a sentence saying what is now true.
- **Branch**: a named line of commits.
- **Merge**: joining one branch into another.
- **Pull request**: a request on GitHub to merge a branch, where the review happens.
- **Push / pull**: send commits to GitHub / fetch commits from GitHub.
- **Test stack**: a private copy of the site with a small sample database, used for checks.
- **Review copy**: a private copy of the site with a pull request's new text highlighted.
- **Deploy**: put a version of `main` on the server.
