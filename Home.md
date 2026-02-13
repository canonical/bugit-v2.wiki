# User Guide

Bugit is a TUI (Terminal user interface) bug reporting tool specifically designed to work with [checkbox](https://github.com/canonical/checkbox). **This guide will assume the user knows how to use checkbox to run test plans.**

## CLI options

Use `bugit.bugit-v2 jira -h` or `bugit.bugit-v2 lp -h` to list all options. For most use cases, directly launch `sudo bugit.bugit-v2 jira` or `sudo bugit.bugit-v2 lp` to enter the TUI.

```
❯ bugit.bugit-v2 jira -h
                                                                                                                               
 Usage: bugit.bugit-v2 jira [OPTIONS]                                                                                          
                                                                                                                               
 Submit a bug to Jira                                                                                                          
                                                                                                                               
╭─ Options ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ --checkbox-submission  -s       FILE  The .tar.xz file submitted by checkbox after a test session has finished. If this     │
│                                       option is specified, Bugit will read from this file instead of checkbox sessions and  │
│                                       enter the editor directly                                                             │
│ --cid                  -c       TEXT  Canonical ID (CID) of the device under test. This is used to pre-fill the "CID" field │
│                                       in the editor                                                                         │
│ --sku                  -k       TEXT  Stock Keeping Unit (SKU) string of the device under test. This is used to pre-fill    │
│                                       the "SKU" field in the editor                                                         │
│ --project              -p       TEXT  Project name (case sensitive) like STELLA, SOMERVILLE. This is used to pre-fill the   │
│                                       "Project" field in the editor                                                         │
│ --assignee             -a       TEXT  Assignee ID. For Jira it's the assignee's email. This is used to pre-fill the         │
│                                       "Assignee" field in the editor                                                        │
│ --platform-tags        -pt      TEXT  Platform Tags. They will appear under "Components" on Jira. This is used to pre-fill  │
│                                       the "Platform Tags" field in the editor                                               │
│ --tags                 -t       TEXT  Additional tags on Jira. This is used to pre-fill the "Tags" field in the editor      │
│ --help                 -h             Show this message and exit.                                                           │
╰─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
```


## Using bugit for the 1st time

After a checkbox session has started (doesn't have to finish), bugit will list them in the landing page. 

<img src="https://github.com/user-attachments/assets/99e0546f-9e42-48ce-892f-2ba7dd3a6c33" />

These correspond to the sessions under `/var/tmp/checkbox-ng/sessions`. Click on a session to list failed and crashed jobs:

<img src="https://github.com/user-attachments/assets/ebd4b1b5-b7c8-4b92-a952-36256512cc51" />

> [!TIP]
> Although bugit is designed to work with checkbox, it's not coupled. You can select the "No session" or "No job" options to skip to editor.


