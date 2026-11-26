# Submitting Rules

When you've tested a rule and want to share it with all users, you can submit it to the cloud rules repository [HyperCopy_Rules](https://github.com/1812z/HyperCopy_Rules). After submitting via Pull Request (PR) and getting it merged, the rule enters the cloud download list — other users can fetch it directly via "Download Cloud Rules" in the app.

## Prerequisites

1. Register a GitHub account (skip if you already have one)
2. Open the [HyperCopy_Rules repository](https://github.com/1812z/HyperCopy_Rules) and tap `Star` for easy access later

## Naming Convention

Rule files use the `RuleName_targetPackage.json` format:

- **Rule Name**: An identifiable name — may differ from the `name` field inside the rule; only used for the cloud repository list display
- **Package Name**: The target app's package name, e.g. `tv.danmaku.bili`, `com.ss.android.ugc.aweme`

Examples: `Bilibili_tv.danmaku.bili.json`, `Douyin_com.ss.android.ugc.aweme.json`

## File Location

Place the file in the corresponding folder based on the rule type:

- Link redirect rules (`category: "link"`) → put in the `link` folder
- Password/text recognition rules (`category: "text"`) → put in the `text` folder
- Secondary dispatch rules (`category: "dispatch"`) → put in the `dispatch` folder

`category` must match the folder. Legacy `address` and `express` values are read as `text`; new rules no longer use them.

## Rule File Format

A rule file is a **flat** single JSON object — every field sits at the top level:

```json
{
  "id": "bilibili_video_parse_open",
  "name": "Bilibili Video",
  "category": "link",
  "enabled": true,
  "matchType": "regex",
  "matchContent": ".*bilibili\\.com.*",
  "extractRegex": ".*\\/video\\/((?:BV[0-9A-Za-z]+|av[0-9]+)).*",
  "clearClipboardAfterJump": true,
  "template": "bilibili://video/${r}",
  "targetPackage": "tv.danmaku.bili",
  "createdAt": 1782825612716
}
```

Before submitting, confirm:

- Matching and extraction each use a single string field — `matchContent` and `extractRegex` — not the legacy `triggerRegexes` / `extractionRegexes` arrays
- The target template lives in the top-level `template` and the target package in `targetPackage`; they are no longer nested inside a `target` object
- Normal rules (`link` / `text`) omit `actionMode`; only `dispatch` rules carry one
- A `dispatch` rule's `actionMode` is `parse_resolve` / `http_resolve` / `webview_resolve`
- Template variable names match the app version (capture groups use `${r}` and `${r_2}`)

See the [Creating Rules](./rule-creation) page for the full field and variable reference.

## Submission Steps

### Step 1: Fork the Repository

1. Open [https://github.com/1812z/HyperCopy_Rules](https://github.com/1812z/HyperCopy_Rules)
2. Tap `Fork` in the top-right to copy the repository to your account

### Step 2: Upload the Rule File

1. Open your forked repository
2. Navigate to the `link`, `text` or `dispatch` folder (based on the rule type)
3. Tap `Add file` → `Upload files`
4. Drag in or select your `.json` rule file
5. Fill in the commit message below, e.g. `Add Bilibili video rule`
6. Tap `Commit changes`

### Step 3: Open a Pull Request

1. Go back to your forked repository's homepage
2. Tap `Contribute` → `Open pull request`
3. Confirm the comparison direction: base repository is `1812z/HyperCopy_Rules` `main` branch, head is your fork's branch
4. Fill in the PR title, e.g. `Add Bilibili video redirect rule`
5. In the description, explain the rule's purpose, test link, and expected result for easier review
6. Tap `Create pull request`

::: tip PR Description Template
```markdown
## Rule Details
- Rule name: Bilibili Video
- Rule category: link
- Target app: Bilibili (tv.danmaku.bili)

## Test Case
- Copied content: https://www.bilibili.com/video/BV1xx
- Expected result: Open the video in the Bilibili app
```
:::

### Step 4: Wait for Review

After submission, the repository maintainer will review it. Once approved and merged, the rule enters the cloud repository — all users can fetch it via "Download Cloud Rules" in the app.

## Notes

- Test the rule locally before submitting to ensure it redirects correctly (see the [Creating Rules](./rule-creation) page for testing methods)
- The rule file must be valid JSON and follow the flat structure described in "Rule File Format" above
- If a similar rule for the same app already exists, consider modifying the original instead of submitting a duplicate
- The package name must match the target app's actual package name, otherwise the redirect won't work
