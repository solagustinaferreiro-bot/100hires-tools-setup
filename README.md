```
# 100Hires - Tools Installation & Setup

This repository details the complete installation and configuration process of the required development tools for the technical evaluation.

## 1. Tools Installed
* **Cursor IDE**: The primary AI-first code editor used for development.
* **Claude Code**: Integrated add-on and authenticated via Anthropic.
* **Codex Add-on**: Successfully added and enabled inside Cursor's extensions.
* **Node.js**: Installed globally to support the required backend environments.
* **Git for Windows**: Installed and configured to enable terminal repository management.

---

## 2. Steps Completed
1. Downloaded and configured the **Cursor IDE**.
2. Installed and logged into the **Claude Code** agent via the command line interface.
3. Searched, configured, and enabled the **Codex** extension inside the Cursor IDE Marketplace.
4. Created a public repository on GitHub (`100hires-tools-setup`).
5. Configured local environment paths for global tools.
6. Cloned the remote repository locally into the editor using Git.

---

## 3. Issues Encountered & Solutions

### Issue 1: Claude Code Missing from Standard Extension List
* **Problem**: When searching for "Claude Code" directly inside the standard Extensions marketplace layout, the plugin didn't appear as an immediate option to install with a single click.
* **Solution**: Initiated a manual installation workflow via the command line interface, downloading the global package and successfully authenticating the environment directly with the Anthropic token.

### Issue 2: Terminal Command Redirection (Composer Interface)
* **Problem**: The shortcuts `Ctrl + Shift + X` and `Ctrl + Shift + P` kept opening the internal Composer/Agent interface instead of running standard IDE environment commands.
* **Solution**: Bypassed the floating AI bar by using the traditional top menu bar (`Terminal -> New Terminal` and `View -> Extensions`) to control the workspace manually.

### Issue 3: Missing Global Git Command
* **Problem**: When attempting to run `git clone`, the PowerShell terminal threw a critical error stating that the term 'git' was not recognized as a cmdlet or executable script.completed the full setup wizard, and completely restarted the Cursor IDE to refresh the system's global PATH environment variables. The second attempt cloned the project perfectly.
```

