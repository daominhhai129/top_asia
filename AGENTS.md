# Repository Guidelines

## Local-to-Staging & GitHub Push Policy

- **Immediate dual-sync after every completed change on local**: Whenever a task/change worked on the local computer is finished and verified, **immediately deploy/push the changes to the staging site (`https://topasia.vn/staging/`) AND commit/push to GitHub (`origin`, branch `main`)**. Never leave completed changes only on local or only on one target.
- **Order & verification**:
  1. Run pre-push checks (`git status`, `git diff --name-status origin/main..HEAD`, syntax/UI verification) and commit/push to `origin` (`https://github.com/daominhhai129/top_asia.git`, branch `main`).
  2. Immediately trigger/execute the staging sync (`https://topasia.vn/staging/`) via the configured deployment channel (e.g., staging Git pull / cPanel deploy / SSH / FTP / Novamira MCP) and verify staging reflects the update.
  3. If no staging deployment channel or credentials are configured/accessible from the local environment, never pretend staging was updated — report clearly that GitHub (`origin/main`) was pushed and state that staging deployment is blocked/pending manual pull or staging connection setup.

## Git & Remote Push Policy

- **Always commit and push all code changes** to `origin` (`https://github.com/daominhhai129/top_asia.git`, branch `main`) when finishing work. Never leave completed changes only as local commits.
- **Strictly ignore and never stage, commit, or push**:
  - **Media uploads** (`wp-content/uploads/` and uploaded site media)
  - **Database files and backups** (`*.sql`, `*.sql.gz`, `*.sqlite`, `*.db`, `*.daf`, `dup-installer/`, `installer.php`, `wp-content/aiowps_backups/`, `wp-config.php`)
  - **3rd-party plugins, parent theme, and WordPress core** (`wp-content/plugins/*` except explicitly tracked custom plugins, `wp-content/themes/flatsome/`, `wp-admin/`, `wp-includes/`, and root WordPress core files)
- **Tracked scope**: `.gitignore` ignores everything (`*`) by default and whitelists only custom project files (`.gitignore`, `AGENTS.md`, `wp-content/themes/giao-dien/`, `wp-content/plugins/ocean-contact-buttons/`, `wp-content/novamira-sandbox/`). Do not force-add (`git add -f`) ignored directories or add 3rd-party plugins without explicit user approval.
- **Pre-push check**: Before running `git push`, inspect `git status` and `git diff --name-status origin/main..HEAD` to confirm only intended custom code changes are included.

## Top Asia Ads Reporting Workflow (`QC/` Folder)

- **Input folder**: `QC/` at the repository root (`d:\Hai\top_asia\QC\`) stores daily pairs of exported advertising reports (`.csv`, `.xlsx`, or `.xls`) for the same date: one for **Google Ads** and one for **Facebook Ads**. (`QC/` remains untracked/ignored by `.gitignore`.)
- **Output location & format**:
  - Generate **two separate mobile-optimized PNG images** directly inside `QC/`:
    - `Top-Asia-Bao-cao-Facebook-YYYY-MM-DD.png`
    - `Top-Asia-Bao-cao-Google-YYYY-MM-DD.png`
  - Company name on all reports: **Top Asia**.
  - Font: **Google Sans** (`C:\Windows\Fonts\GoogleSans-*.ttf`).
- **Required metrics (plain-language & executive-friendly)**:
  - Keep metrics easy to understand for leadership who may not know technical ads jargon, while including essential indicators:
    - **Tổng số tiền đã chi** (Total spent)
    - **Chi phí / 1 lượt bấm** or **Chi phí / 1 tin nhắn** (Cost per click / Cost per result)
    - **Số lần xuất hiện** (Impressions; plus Reach / *Số người đã xem* for Facebook)
    - **Tỉ lệ bấm xem (CTR)** for Google Ads (`Clicks / Impressions`, explained plainly as *~N lượt hiện có 1 lượt bấm*) and **Tỉ lệ khách nhắn tin** / conversion rate for Facebook Ads (never mislabel non-click metrics as CTR)
    - **Giờ đông khách nhất** & hourly activity chart for Google Ads
- **Formal reporting tone**:
  - Never use casual headings such as *"Tóm tắt nhanh cho Ban Lãnh Đạo"*.
  - Use formal, polite Vietnamese reporting language suited for submitting an official report to leadership (e.g., *"Kính trình Ban Lãnh đạo"*, *"Báo cáo đánh giá hiệu quả"*).
- **Reusable generator**: Skill and script are stored at `C:\Users\Pro ID\.agents\skills\top-asia-qc-report\SKILL.md` (`scripts\generate_qc_reports.mjs`). Always inspect the generated PNGs visually before reporting completion.
- **Daily 09:00 AM automated scan**: Every day at **09:00 AM (`Asia/Ho_Chi_Minh`)**, scan `d:\Hai\top_asia\QC\` for the latest matching pair of Facebook Ads and Google Ads Excel/CSV files; if a new or updated pair is detected (missing PNGs or source files newer than existing PNGs), automatically generate both report PNGs in `QC/` and notify the user with the file links and key figures.


