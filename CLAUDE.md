# Instructions for maintaining these tools

These are single-file HTML tools used by a chartered accountant (not a coder). Requests arrive as GitHub issues labelled `tool-request` (created from each tool's "Report a problem" box) or in chat.

## Working rules
- Each tool is one self-contained HTML file. Keep everything in that file; do not add a build step.
- Make only the change asked for, plus its consequential changes. Do not refactor or restyle unasked.
- Bump the tool's version on every change: `TOOL_VERSION` in FS_Builder.html (`YYYY-MM-DD` plus a letter); `window.__TOOL.version` in GST_Reco_Tool.html; `APP_VER` (twice) and `window.__TOOL.version` in Salary_Tax_Calculator.html (`YYYY.MM.DD-n`).
- GST_Reco_Tool.html and Salary_Tax_Calculator.html share the same "Report a problem" block (search for `Report a problem: ready-to-send change request`); keep it in step in both files.
- Test in a headless browser before committing: the page must load with no script errors.
- Never commit client data, backups, TB files or anything with client names, PANs or amounts. This repository is public.
- When a request is done: commit with a message that names the issue (`Fixes #N`), and comment on the issue in plain language what changed and what the user should re-check.

## Accounting rules the tools must follow
- FY 2026-27 (Tax Year 2026-27) tax calculations apply the Income-tax Act 2025.
- Workings in absolute rupees are rounded to whole numbers; decimals only when shown in thousands, lakhs etc.
- Schedule III (Division I, non-Ind AS) presentation follows the ICAI Guidance Note on Division I; CARO 2020 follows the ICAI Guidance Note on CARO 2020. If a needed source is not available, stop and ask the user - do not substitute another source.
- In review documents and author fields, use "Reviewer" - never mention Claude.

## Runtime notes
- Each tool runs three ways: as a local file, from GitHub Pages, and inside Claude (FS Builder: `PLAT.inFrame`; the others: `window.claude`). Keep all three working. Inside Claude, browser alert/confirm/prompt, downloads and print are blocked, so the tools use their own dialogs (uiConfirm / uiPrompt / uiAlert) and the downloads capability.
- Tally is reached through TallyBridge at `http://localhost:9001` (setting `DB.settings.bridge`).
