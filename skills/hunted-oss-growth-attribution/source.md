Hugging Face Search models, datasets, users... Ctrl K

-
- Log In
- Sign Up

Datasets:

Gingiris /

oss-growth-attribution
Like 0

Tasks:
Text Generation

Text Classification

Languages: English
Chinese

Size: n<1K

Tags: open-source
oss-marketing
growth-attribution
github-stars
github-trending
hacker-news
+ 10
License: mit

Dataset card Files Files and versions xet
Community

main
oss-growth-attribution / SKILL.md

Gingiris
Add bilingual community and resource pack CTA
d2350b7 verified about 2 months ago

oss-growth-attribution / SKILL.md

oss-growth-attribution / SKILL.md

Top

preview code
|
Download

Raw History Blame Contribute Delete Safe

3.86 kB

*:last-child]:rounded-b-lg min-h-[100px]"> metadata name: oss-growth-attribution
description: >-
Reconstruct an open-source project&#x27;s growth channels, key content, and
stage-by-stage attribution from GitHub history and public web evidence. Use
this skill when asked to research GitHub star growth, identify launch and
amplification channels, explain viral milestones, find representative posts or
videos, compare Product Hunt/Show HN/Reddit/KOL impact, or produce an
evidence-backed OSS growth attribution report.

OSS Growth Attribution

Produce an auditable growth reconstruction, not a generic marketing checklist.

Workflow

- Resolve the canonical repository and validate it against the product domain.

- Fetch GitHub repository metadata, releases, earliest commits, and timestamped stargazers.

- Build a star timeline with daily resolution around spikes and monthly resolution elsewhere.

- Search GitHub Trending, Reddit, Hacker News, Product Hunt, X, LinkedIn, Instagram, TikTok, YouTube, developer media, technical blogs, and localized communities.

- Extract original content URLs; never substitute search-result URLs when an original URL is available.

- Normalize items to the evidence schema .

- Align publication times with star velocity using the attribution model .

- Divide history into preparation, community seed, accumulation, breakout, localization/SEO, and ecosystem stages. Omit unsupported stages.

- Report representative content per channel with hook, format, audience, funnel role, and original link.

- List channels searched but not evidenced. Absence of public evidence is not proof an event never happened.

Source priority

- GitHub REST API and repository commits/releases

- Original posts, videos, launch pages, and project-owned pages

- Independent archives or channel-specific analytics pages

- Search result snippets only as discovery or dated snapshots

Use the API playbook . Follow the environment's web-access skill for browsing.

Attribution guardrails

- Label API fields and original posts as observed .

- Label cross-source temporal conclusions as inferred .

- Label percentage shares as modeled ; use ranges, never fake precision.

- Do not credit a channel merely because it is common in OSS marketing.

- Treat GitHub Trending as both an outcome of prior velocity and an amplification channel.

- Do not sum overlapping platform effects as independent last-click conversions.

- Without first-party traffic, UTM, or referral logs, state uncertainty of at least ±10–15 percentage points.

- Never claim Product Hunt or Show HN impact without a canonical launch/discussion URL or strong corroboration.

Required output

Return an executive conclusion, attribution limits, stage timeline, channel contribution ranges, key content table with original URLs, hook analysis, unsupported hypotheses, exact-attribution instrumentation, and next-stage action plan. Every material claim needs a URL or a clear modeled label.

加入出海社群与购买资料包 · Community & Resources

- 加入出海社群： 微信添加 staywildgrow ，留言「 加入社群 」即可。

- 购买资料包： 微信添加 staywildgrow ，咨询购买 Gingiris 出海资料包，价格 599 元人民币 。

- Join the global growth community: Add staywildgrow on WeChat and send “加入社群” (join the community).

- Get the resource pack: Add staywildgrow on WeChat to purchase the Gingiris global growth resource pack for CNY 599 .

社群与资料包为可选入口，不影响本开源 Skill 的安装和使用。

The community and paid resource pack are optional; neither is required to install or use this open-source skill.