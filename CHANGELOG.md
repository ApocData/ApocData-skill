# Changelog

All notable changes to the ApocData Skill are documented in this file.

---

## [v2.0.9] — 2026-09-15

### Fixed

- 品牌名大小写纠正：全文 `Apocdata`（小写 d）统一改为 `ApocData`（大写 A + 大写 D），含文档标题、正文、竞品对比表与 `ApocData Cloud` 表述。

## [v2.0.5] — 2026-08-27

### Fixed

- Removed the unavailable Gitee archive command after its `v2.0.4` URL was verified to return HTTP 404.
- Updated active GitHub install commands and the installer default to `v2.0.5`.

## [v2.0.4] — 2026-08-27

### Fixed

- Corrected `announcements` date parameters to canonical `startDate/endDate`, while documenting the compatible `start/end` aliases.
- Corrected stock search semantics: `q` searches name/code only; `industry` is a separate exact filter; B-share codes are filtered but delisted A shares may remain.
- Documented `announcements.summary` as optional because asynchronous summary generation may be delayed or unavailable.
- Updated active install commands and the installer default from `v2.0.2` to `v2.0.4`.

## [v2.0.3] — 2026-08-26

### Fixed（文档层，基于对 v2.0.0/v2.0.2 接口的实测核对）

- `references/group-a-quote.md`：
  - A5 段「已自动排除 B 股」措辞不准确——`stocks` 库内 B 股（如 201872 招港B）、退市股（如 605081 退市太和）可被 `q=` 搜出，调用方需按 symbol 过滤 A 股段（含科创板 688 / 创业板 301）。
  - A5 段服务边界改为「主覆盖 A 股，库内残留个别 B 股/退市股/H 股公告需过滤」。
- `references/group-e-events.md`：
  - E2 段移除并不存在的 `sentiment` 返回字段（接口当前根本不返回该键，非"空值"）。
  - E2 段 fields 裁剪示例中的 `sentiment` 改为 `keywords`。
  - E2 段新增 H 股公告混入 A 股流、超大 `content`（招股书可达 70 万字+）的调用提示框。
- `references/group-c-capital.md`：C2 `hsgt` 段注明 `south_money`（南向/港股通）为港股方向资金流，不涉及港股可忽略、仅用 `north_money`。
- `references/boundaries.md`：
  - 错误码表补「枚举校验因接口而异」：`sector-flow` 校验 `type`、`margin` 校验 `exchange`；`announcements`/`hsgt` 不校验 `type`（实测 `type=foobar` 返回 200 正常数据）。
  - 表后新增警告框说明枚举校验因接口而异，避免调用方误以为所有接口都做枚举校验。

> 本次为纯文档层修正，不改变任何接口行为。

---

## [v2.0.2] — 2026-08-24

### Fixed

- Cleaned up stale weekend data in `stock_hot_dc` (hot-rank): data bridge was writing
  Friday's prices with Saturday/Sunday trade_dates, causing API to return non-trading-day
  records as "latest". Removed 1,595 dirty records (8/22 + 8/23).
- Updated all install script references from v2.0.0 → v2.0.2 across SKILL.md, README,
  README.zh-CN, install.sh, docs/skill/*, and blade-service skill-template.

### Changed

- Install command now points to v2.0.2 tag.

---

## [v2.0.0] — 2026-08-12

### 🏗️ Breaking: Multi-file restructuring

The single-file SKILL.md (1182 lines / 47KB) has been split into a multi-file
structure following Claude Code skill conventions:

- **Entry SKILL.md** slimmed from 1182 → ~180 lines (token reduction: ~70%+ for simple queries)
- **14 reference files** in `references/` directory, loaded on demand
- **Progressive loading**: simple queries now only load entry + 1 reference file

### Added

- `references/boundaries.md` — Interface boundaries, HTTP headers, error codes, cache strategy, freshness SLA
- `references/group-a-quote.md` through `references/group-k-agent.md` — 11 endpoint group files
- `references/examples.md` — 5 multi-endpoint analysis scenarios
- `references/safety-rules.md` — 6 mandatory financial output safety rules
- `scripts/install.sh` — One-line install script for multi-file structure
- `CHANGELOG.md` — This file

### Changed

- Installation command updated from single-file `curl` to `tar.gz` extraction
- YAML front matter `description` enhanced with Chinese trigger keywords
- Scenario quick-reference table preserved in entry file for routing
- Endpoint dictionary moved to `references/` with navigation table

### Migration from v1.x

```bash
# Old (v1.x, single file) — no longer recommended
curl -L --fail -o ~/.claude/skills/apocdata/SKILL.md \
  https://raw.githubusercontent.com/ApocData/ApocData-skill/v1.1.0/SKILL.md

# New (v2.x, multi-file) — recommended
mkdir -p ~/.claude/skills/apocdata
curl -sL https://github.com/ApocData/ApocData-skill/archive/refs/tags/v2.0.2.tar.gz \
  | tar xz -C ~/.claude/skills/apocdata --strip-components=1
```

---

## [v1.1.0] — 2026-08-03

### Added

- Global `?fields=` support for all 45 active endpoints
- Global `?format=compact` columnar output mode (60-70% token savings)
- HTTP response headers: `X-Tdc-Limit-*`, `X-Tdc-Coverage-*`, `X-Tdc-Freshness-*`
- `Cache-Control` headers for all endpoints
- `/profile/full` comprehensive profile endpoint (8 dimensions)
- `/factor-categories` endpoint
- Error code system via `X-Tdc-Error-Code` / `X-Tdc-Error-Field` headers
- Financial output safety constraints (6 mandatory rules)
- Scenario quick-reference table (13 intent → endpoint combinations)

### Fixed

- Parameter validation: structured error responses with HTTP 400
- Limit truncation now reported via `X-Tdc-Limit-Truncated` header
- Data sparsity annotation via `X-Tdc-Coverage: sparse` header

---

## [v1.0.0] — 2026-05-26

### Initial release

- 45 active A-share data endpoints across 11 groups
- Zero-auth, zero-dependency (pure HTTP GET + curl)
- OpenAPI 3.0 JSON spec for GPT Actions / Coze / Dify integration
- Key differentiators:
  - Announcements with full Markdown content + AI summary
  - 150+ quantitative factor registry
  - Retail investor perspective data (limit-up board, hot money, dragon-tiger)
- Compatible with Claude / ChatGPT / Qwen / Kimi / DeepSeek
