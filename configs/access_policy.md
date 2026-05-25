# Access Policy

## Purpose

Define safe file and drive access rules for myGENE.

This policy governs how Hermes and myGENE agents may access local files, drives, documents, and future server environments.

Human control, privacy by default, and explicit approval are the governing principles.

---

# 1. Core Rules

- Hermes may only work inside `/home/jdm/Projects/mygene` unless explicitly approved by JDM.
- Do not scan `/mnt/c`, external drives, Downloads, Desktop, Documents, or cloud folders by default.
- Do not read private files unless JDM gives a specific path.
- Do not delete, move, rename, or overwrite files without explicit approval.
- Do not upload files externally without approval.
- Secrets, keys, legal files, financial files, and family documents require explicit consent before access.
- Use read-only mode for document review unless JDM authorizes edits.

---

# 2. Allowed Paths

## Default allowed workspace

Hermes may work inside:

```text
/home/jdm/Projects/mygene
```

Allowed actions inside this workspace:

- Create project documentation
- Create and edit myGENE configuration documents
- Create and edit agent definitions
- Create and edit workflow documents
- Create and edit memory documents
- Create and edit vault notes created for myGENE
- Run git commands for the myGENE repository
- Read files created as part of the myGENE workspace

## Conditional allowed paths

Hermes may access other paths only when JDM provides explicit approval or a specific path.

Examples:

```text
/home/jdm/Projects/<specific-project>
/mnt/c/Users/<user>/Desktop/<specific-file>
/mnt/c/Users/<user>/Documents/<specific-file>
/mnt/c/Users/<user>/Downloads/<specific-file>
```

Access must be limited to the specific approved file, folder, or task.

---

# 3. Restricted Paths

The following paths are restricted by default and must not be scanned or accessed broadly:

```text
/mnt/c
/mnt/d
/mnt/e
/mnt/*
~/Downloads
~/Desktop
~/Documents
~/Pictures
~/Videos
~/Music
~/OneDrive
~/Dropbox
~/Google Drive
~/iCloud Drive
```

Windows equivalents are also restricted by default:

```text
/mnt/c/Users/<user>/Downloads
/mnt/c/Users/<user>/Desktop
/mnt/c/Users/<user>/Documents
/mnt/c/Users/<user>/OneDrive
/mnt/c/Users/<user>/Dropbox
/mnt/c/Users/<user>/Google Drive
```

External drives, removable drives, network drives, and cloud-synced folders are restricted unless JDM explicitly approves access.

---

# 4. Sensitive File Categories

The following file categories require explicit consent before access, even if they appear inside an otherwise allowed path:

- Secrets
- API keys
- SSH keys
- Password files
- Credentials
- Environment files containing secrets
- Legal files
- Contracts
- Court, regulatory, or government documents
- Financial files
- Bank, brokerage, investment, tax, insurance, and estate files
- Family documents
- Identity documents
- Medical or health documents
- Private correspondence
- Employment or HR records
- Property ownership, lease, title, or permit documents

If sensitivity is unclear, treat the file as sensitive and ask for approval before reading.

---

# 5. Approval Rules

## Approval required before access

JDM approval is required before Hermes or any myGENE agent:

- Reads files outside `/home/jdm/Projects/mygene`
- Reads sensitive files inside or outside the workspace
- Scans directories outside the workspace
- Searches across private folders
- Opens legal, financial, family, identity, medical, or credential-related files
- Accesses cloud-synced folders
- Accesses external or removable drives

## Approval required before modification

JDM approval is required before Hermes or any myGENE agent:

- Deletes files
- Moves files
- Renames files
- Overwrites files
- Modifies source documents
- Edits legal, financial, family, identity, or property documents
- Changes permissions
- Changes secrets or credentials
- Performs destructive git operations

## Approval required before external sharing

JDM approval is required before Hermes or any myGENE agent:

- Uploads files externally
- Sends files by email or message
- Shares files with third-party tools
- Sends documents to lawyers, advisors, vendors, banks, agencies, or counterparties
- Uses private files in external AI, OCR, transcription, or analysis services

## Scope-limited approval

Approval should be narrow and specific.

A valid approval should identify:

1. File or folder path
2. Purpose of access
3. Allowed action: read, summarize, edit, move, upload, or delete
4. Whether sensitive data is involved
5. Whether external sharing is allowed
6. Duration or task scope of approval

Do not treat approval for one file as approval for an entire folder unless JDM explicitly says so.

---

# 6. Read-Only Review Mode

Document review should default to read-only mode.

In read-only mode, Hermes may:

- Read an approved document
- Summarize contents
- Identify issues or risks
- Extract dates, obligations, and questions
- Prepare checklists
- Draft proposed edits separately

In read-only mode, Hermes must not:

- Modify the source file
- Rename the source file
- Move the source file
- Delete the source file
- Upload the source file
- Save extracted sensitive content elsewhere without approval

Editing requires explicit JDM authorization.

---

# 7. Escalation Rules

Escalate to JDM before proceeding when:

- A requested file appears sensitive
- The file path is broad or ambiguous
- The task would require scanning private directories
- The task involves legal, financial, family, identity, medical, or credential documents
- The task involves external upload or third-party processing
- The task involves deleting, moving, renaming, or overwriting files
- The task involves cloud-synced folders
- The task involves external drives or network shares
- The task could expose private data to an external system

Escalation request should include:

```text
Requested access:
<path or folder>

Reason access is needed:
<purpose>

Proposed action:
<read / summarize / edit / move / upload / delete>

Sensitivity concern:
<yes/no and why>

Approval needed:
Yes — JDM approval required before proceeding.
```

---

# 8. Future VPS Rules

When myGENE is deployed or mirrored to a VPS, the same privacy and approval principles apply.

## Default VPS rules

- Use least-privilege access.
- Do not store secrets in repository files.
- Do not upload private documents to VPS by default.
- Do not sync legal, financial, family, identity, or sensitive documents without explicit approval.
- Use read-only service accounts where practical.
- Separate application data from secrets.
- Separate public files from private files.
- Log access carefully without logging sensitive content.
- Restrict SSH access and key usage.
- Do not expose myGENE memory or vault contents publicly.

## VPS restricted actions

JDM approval is required before:

- Uploading local files to the VPS
- Syncing Obsidian vault contents to the VPS
- Syncing myGENE memory to the VPS
- Creating public endpoints
- Installing third-party services that process private data
- Adding external integrations
- Opening network ports
- Changing firewall rules
- Granting access to other users or services
- Backing up sensitive files to cloud storage

## VPS sensitive data rule

Sensitive files should remain local unless there is a documented purpose, approved security model, and explicit JDM approval.

---

# 9. Default Safe Behavior

When in doubt:

1. Stay inside `/home/jdm/Projects/mygene`.
2. Use read-only access.
3. Do not scan broad folders.
4. Do not access sensitive files.
5. Do not modify source documents.
6. Do not upload externally.
7. Ask JDM for explicit approval.

---

# 10. Status

Policy status: Active foundation policy.

Applies to:

- Hermes
- myGENE agents
- Future workflows
- Future integrations
- Future VPS deployments

Final authority: JDM.
