# Creating Rules

HyperCopy supports custom rules, allowing you to write copy-to-open logic for any app. This page covers how to create and test rules — no low-level knowledge required.

## Creating Rules

Tap the `+` button in the bottom-right corner of the **Rules** page to reveal two options:

- **Simulated Browser**: Automatically captures web redirects, ideal for extracting app deep links from share URLs
- **Add Rule**: Manually fill in rule fields, suitable when you already know the target redirect template

### Method 1: Simulated Browser Capture

Use this when a short link requires a web redirect to obtain the app deep link, such as Douyin or Xiaohongshu share links.

1. Tap `+` → select "Simulated Browser"
2. Paste a share link or web address into the address bar
3. Wait for the page to load
4. Tap the "Open in App" button on the web page
5. The app automatically intercepts non-web redirects like `bilibili://`, `snssdk1128://`, `intent://`
6. The page displays the **source URL** and **target redirect address** (long-press to copy)
7. Tap "Add Rule" — the source and redirect info are auto-filled into the rule editor
8. Review the matching conditions, supplement as needed, and save

::: tip
The simulated browser runs entirely within the app — no system browser pops up. It's great for repeatedly capturing redirect addresses from different links.
:::

### Method 2: Manual Creation

Use this when you already know the target app's redirect template and want to fill in the rule directly.

1. Tap `+` → select "Add Rule"
2. Fill in the rule fields (see below)
3. Save the rule

#### Rule Fields

| Field | Purpose | Example |
|-------|---------|---------|
| Rule Name | For easy identification | Bilibili Video |
| Rule Category | Determines the rule's purpose and folder | `link` |
| Match Type | How the copied content is compared against the match content | `regex` |
| Match Content (`matchContent`) | Checks if copied content matches this rule; one string only | `.*bilibili\.com.*` |
| Extract Regex (`extractRegex`) | Extracts parameters; one string only, or empty | `.*\/video\/(BV[0-9A-Za-z]+).*` |
| URL Parsing (`urlParsingEnabled`) | Enables URL component variables; off by default | `false` |
| Target Template (`template`) | Builds the final redirect address | `bilibili://video/${r}` |
| Target Package (`targetPackage`) | The target app's package name | `tv.danmaku.bili` |

The rule JSON is **flat** — the target template and target package sit at the top level instead of being nested inside a `target` object:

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

Each rule keeps only two regex fields — `matchContent` and `extractRegex` — not the legacy `triggerRegexes` / `extractionRegexes` arrays. An empty extract regex skips extraction; `${input}` remains available.

When migrating multiple regexes, merge them only when their behavior can be preserved. Otherwise, split them into independent rules and check each rule's capture groups and template variables. Do not discard all but the first pattern.

### Rule Categories

`category` decides what a rule does and which folder it belongs in:

| Category | Meaning | Folder |
|----------|---------|--------|
| `link` | Link redirect rule; builds the target Intent directly | `link/` |
| `text` | Password/text recognition rule | `text/` |
| `dispatch` | Secondary dispatch rule; transforms content into new content | `dispatch/` |

Legacy `address` and `express` values are read as `text`; new rules no longer use them.

### Match Types

`matchType` applies to every category and defaults to `regex`:

| Value | Meaning |
|-------|---------|
| `regex` | Match with a regular expression |
| `contains` | Plain-text contains match (case-insensitive) |
| `exact` | Plain-text exact match (case-insensitive) |

With `contains` or `exact`, write the match content as plain text — no regex escaping needed.

### Execution Modes

**Normal rules** (`link` / `text`) no longer write `actionMode`. After a hit, parameters are extracted with the extract regex and substituted into the target template to build the Intent. Legacy `parse_and_open` / `direct_open` / `webview_resolve_and_open` values are still read for compatibility, but they no longer affect the redirect once imported.

An empty target template falls back to `${input}`, handing the original copied content to the target package — that does not launch the app's home screen. Fill in the target template whenever a real deep link is needed.

**Dispatch rules** (`dispatch`) keep their own `actionMode`. Their template output re-enters the dispatch chain (up to three rounds) instead of building a normal app redirect:

- **Direct Transform** (`parse_resolve`): No network request; `${redirectUrl}` equals the current input
- **HTTP Resolve** (`http_resolve`): Follows one HTTP redirect and provides the result as `${redirectUrl}`
- **WebView Resolve** (`webview_resolve`): If HTTP returns no new address, waits for a hidden WebView's page script redirect and provides the result as `${redirectUrl}`

Write legacy dispatch modes `parse_and_open` / `webview_resolve_and_open` as `parse_resolve` / `http_resolve`. Dispatch rules never open an app directly — leave the target package empty.

### Template Variables

Use the following variables in the target template to substitute content:

| Variable | Meaning |
|----------|---------|
| `${r}` | The 1st capture group of the single extract regex |
| `${r_2}` | The 2nd capture group; later groups are `${r_3}`, `${r_4}` |
| `${input}` | The original copied content |
| `${url:input}` | The first URL extracted from the original copied content, useful for links wrapped in extra text |
| `${raw:variable}` | The original variable value without URI encoding, useful for `intent://` templates |
| `${redirectUrl}` | Dispatch rules only; its value depends on the dispatch mode. Unavailable to normal rules |

Missing variables are replaced with empty strings. Update capture references when merging extraction regexes. For example, the 2nd group of a second regex becomes `${r_2}` once it is the second capture group of the merged regex.

::: warning Compatibility with the app version
Field names and capture group variable names must match the app version, otherwise rules fail silently.

- **Field names**: The rules in this repository use `matchContent` and `extractRegex`. The app currently reads `matchRegex` and `parameterRegex` (and still reads the legacy array fields `triggerRegexes` / `extractionRegexes` for compatibility). If the app does not yet recognize the new field names, a rule is read as an empty match regex with an empty template — the symptom is a rule that never matches, or one that hands the raw content straight to the target app.
- **Variable names**: The same applies to capture groups. The rules in this repository use `${r}` and `${r_2}`, and the keys the app registers must match. If the app switches to `${r1}` / `${r1_2}` naming, the repository's `${r}` / `${r_2}` / `${raw:r}` references must be updated together, otherwise those variables resolve to empty values.
:::

### URL Component Parsing

Enable `urlParsingEnabled` only when URL components are needed. Parsing always starts from the extract regex result; when the extract regex is empty, that result is the original input. The value must follow Java `URI` syntax and include a scheme; custom schemes are allowed.

This enables `${r_protocol}`, `${r_host}`, `${r_port}`, `${r_encoded_path}`, `${r_segmentN}`, `${r_parameter_xxxx}`, and `${r_fragment}`. The encoded path retains percent encoding; path segments and the fragment are decoded. Query parameter names are UTF-8 decoded, and repeated names use the first value.

An invalid URI, or a non-empty extract regex without a first capture value, returns `invalid_url` and stops the redirect without falling back to system link handling.

### Example Rules

**Bilibili Video** (link rule)

Copy `https://www.bilibili.com/video/BV1xx` → open the video in the Bilibili app

- Match content: `.*bilibili\.com.*`
- Extract regex: `.*\/video\/(BV[0-9A-Za-z]+).*`
- Target template: `bilibili://video/${r}`
- Target package: `tv.danmaku.bili`

**Amap Address** (text rule)

Copy text containing "address", "province", or "city" → search directly in Amap

- Match content: `(?=.*(地址|省|市|镇)).{10,}`
- Target template: `androidamap://poi?keywords=${input}`
- Target package: `com.autonavi.minimap`

**Douyin Short Link** (link rule)

Copy `https://v.douyin.com/xxxxx` → extract the video ID and open it in Douyin

- Match content: `.*v\.douyin\.com.*`
- Extract regex: `\/(?:note|video)\/([^\/?#]+)`
- Target template: `snssdk1128://aweme/detail/${r}`
- Target package: `com.ss.android.ugc.aweme`

**Short Link Restore** (dispatch rule)

Copy `https://t.cn/xxxxx` → follow one HTTP redirect and hand the restored result back to the dispatch chain

- Category: `dispatch`
- Execution mode: `http_resolve`
- Match content: `.*t\.cn.*`
- Extract regex: leave empty
- Target template: `${redirectUrl}`

## Testing Rules

After saving a rule, verify it works using the methods below.

### Copy Trigger Test

1. Copy a test text or link (e.g., share a Douyin video link)
2. Observe whether HyperCopy automatically recognizes and redirects to the target app
3. If no redirect occurs, check whether the match content hits the copied content and whether the rule is enabled
4. If the redirect target is wrong, check the extract regex and the template variables

### Troubleshooting

- **Rule doesn't trigger**: Confirm the rule switch is on; verify the match content matches the copied text
- **Empty template variable**: Confirm the variable name matches the app version (`${r}` or `${r1}`), and that the extract regex actually matches
- **Target app doesn't open**: Confirm the target package is correct and the target app is installed
- **Short link no response**: Short links must be restored to a real address first — use a `dispatch` rule with one HTTP resolve
