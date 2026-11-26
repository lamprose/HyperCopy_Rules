## HyperCopy 云端仓库

### 配置上传

链接跳转配置放link文件夹，口令配置放text文件夹，二次分发配置放dispatch文件夹

### 命名规则

`配置名称_应用包名.json` 如 `B站国际版视频_com.bilibili.app.in.json`

配置名称仅云端仓库下载界面可见，具体名称见配置里的字段。

### HyperLink 新格式

- 规则 JSON 是扁平结构：匹配、提取、目标模板、目标包名都写在顶层，字段为 `matchContent` / `extractRegex` / `template` / `targetPackage`，不再嵌套 `target` 对象。
- 每条规则只保留 `matchContent` 和 `extractRegex` 单字符串字段，不再使用 `triggerRegexes` / `extractionRegexes` 数组。
- 本仓库按保留匹配能力的方式迁移：能等价合并的正则合并，不能等价合并的拆成独立规则，并同步调整捕获组模板，不直接丢弃后续模式。
- 当前 39 条规则全部保留。123网盘、小红书、快手、百度网盘、阿里云盘、快递100的多正则均已合并，无需拆分；123网盘的分享码与可选提取码分别使用 `${r}` 和 `${r_2}`。
- 普通规则（`link` / `text`）不写 `actionMode`，统一由匹配结果构造 Intent；只有分发规则写 `actionMode`，取值为 `parse_resolve` / `http_resolve` / `webview_resolve`。`${redirectUrl}` 仅供分发规则使用。
- `urlParsingEnabled` 缺省为 `false`；仅使用 URL 组件变量时开启。迁移后的现有规则不依赖这些变量，无需开启。
- 字段名与捕获组变量名需与应用版本一致，改动时需同步核对应用侧的读取逻辑。

完整字段与变量说明见[制作规则](docs/rule-creation.md)。
