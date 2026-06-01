Bugit is a TUI (Terminal user interface) bug reporting tool specifically designed to work with [checkbox](https://github.com/canonical/checkbox). **This guide will assume the user knows how to use checkbox to run test plans.** Bugit allows mouse interactions so you can use it like a regular desktop app. 

## CLI options

Use `bugit.bugit-v2 jira -h` or `bugit.bugit-v2 lp -h` to list all options. For most use cases, directly launch `sudo bugit.bugit-v2 jira` or `sudo bugit.bugit-v2 lp` to enter the TUI.

```
$ bugit.bugit-v2 jira -h
                                                                                
 Usage: bugit.bugit-v2 jira [OPTIONS]                                           
                                                                                
 Submit a bug to Jira                                                           
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --checkbox-submission  -s       FILE  The .tar.xz file submitted by checkbox │
│                                       after a test session has finished. If  │
│                                       this option is specified, Bugit will   │
│                                       read from this file instead of         │
│                                       checkbox sessions and enter the editor │
│                                       directly                               │
│ --cid                  -c       TEXT  Canonical ID (CID) of the device under │
│                                       test. This is used to pre-fill the     │
│                                       "CID" field in the editor              │
│ --sku                  -k       TEXT  Stock Keeping Unit (SKU) string of the │
│                                       device under test. This is used to     │
│                                       pre-fill the "SKU" field in the editor │
│ --project              -p       TEXT  Project name (case sensitive) like     │
│                                       STELLA, SOMERVILLE. This is used to    │
│                                       pre-fill the "Project" field in the    │
│                                       editor                                 │
│ --assignee             -a       TEXT  Assignee ID. For Jira it's the         │
│                                       assignee's email. This is used to      │
│                                       pre-fill the "Assignee" field in the   │
│                                       editor                                 │
│ --platform-tags        -pt      TEXT  Platform Tags. They will appear under  │
│                                       "Components" on Jira. This is used to  │
│                                       pre-fill the "Platform Tags" field in  │
│                                       the editor                             │
│ --tags                 -t       TEXT  Additional tags on Jira. This is used  │
│                                       to pre-fill the "Tags" field in the    │
│                                       editor                                 │
│ --help                 -h             Show this message and exit.            │
╰──────────────────────────────────────────────────────────────────────────────╯
```


## Using Bugit for the 1st Time

After a checkbox session has started (doesn't have to finish), bugit will list them in the landing page. 

<img src="https://github.com/user-attachments/assets/99e0546f-9e42-48ce-892f-2ba7dd3a6c33" />

These correspond to the sessions under `/var/tmp/checkbox-ng/sessions`. Click on a session to list failed and crashed jobs:

<img src="https://github.com/user-attachments/assets/ebd4b1b5-b7c8-4b92-a952-36256512cc51" />

> [!TIP]
> Although bugit is designed to work with checkbox, it's not coupled. You can select the "No session" or "No job" options to skip to editor.

Bugit should enter the editor page.

## Report Editor Page

The editor page is basically a form with some pre-filled fields for convenience. 

> [!WARNING]
> The 2 required fields are the **title** and **project name**. Once these 2 fields are filled in, the submit button at the bottom of the page will light up and allow the bug to be submitted

<img src="https://github.com/user-attachments/assets/4edd87cb-9a0d-4084-8522-9d7673095cb6" />

## Jira/Launchpad Authentication

Once you are done editing the bug report, scroll to the bottom of the page and click submit. Bugit will now ask you for an authentication token.

### Jira

<img src="https://github.com/user-attachments/assets/af32c725-7eea-4221-9ca9-c3159f43c9c2" />

Follow the link on that page and generate a classic API token, **not the token with scopes**

<img src="https://github.com/user-attachments/assets/f14a9f84-c883-4e43-b464-81d0db577190" />

As with all API tokens, you should keep this token safe like a password. If you click the "Cache credentials until next boot", bugit will temporarily write your token to the snap's `/tmp` directory, which is cleared after a reboot. This option is NOT selected by default.

### Launchpad

Bugit will display a authenticator wizard on screen and generate a URL. Note that the authentication URL may be clipped if your terminal is too small. Use your terminal's shortcut to zoom out and **make sure to paste the URL ending with "DESKTOP_INTEGRATION" into the browser.** This URL will take you to launchpad's authentication page where you can choose how long bugit's permission will last. The recommended length is **1 hour**. Once you are done and launchpad tells you to return to the application, come back to bugit and click "Finish Browser Authentication". 

<img src="https://github.com/user-attachments/assets/5e56e58d-ba86-4cf5-80a3-8199d124e81e" />


If successful, a new, green button will appear that allows you to enter the submission page.

## Final submission

Now bugit will start creating the bug and uploading the attachments. There's nothing to do here, just sit back and wait for bugit to do its job.

## What if DUT crashes / accidentally closed bugit while editing / submission failed

Bugit has a auto-save feature that will capture the current state of your bug report every other second (behaves exactly like VS Code's `afterDelay` setting). The auto-save status is shown on the top left corner of the editor page:

<img alt="image" src="https://github.com/user-attachments/assets/bd42a38d-5f52-4b5c-a41e-751cd1d1d2d2" />

After you relaunch bugit, all the auto-save files will be listed first before the session selection screen:

<img src="https://github.com/user-attachments/assets/8d953503-bab0-4561-821a-a0af19c8fb68" />

Click on any of the auto-save buttons to jump to the editor with the data from that save.

## Special: Local Submitter

In v0.2.10, the `bugit.bugit-v2 local` command was added to allow users to save bug reports to a local tar.xz file. This is useful when the device you are testing cannot connect to the internet or Jira/Launchpad isn't reachable. 

To use this, run `sudo bugit.bugit-v2 local`. The entire bug creation sequence is exactly the same as Jira and Launchpad, except at the very end where bugit reports that it has finished, a path to the tar.xz file is shown instead of a URL. 

Once you have the tar.xz file, you can submit it to Jira or Launchpad with `bugit.submit jira /path/to/your/file` or `bugit.submit lp /path/to/your/file`. This command is fully automatic, taking you straight to the submission progress page that would normally appear at the very end of a bug creation sequence. 
