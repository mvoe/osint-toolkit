<div align="center">

<p><code>DISCOVER · VERIFY · DOCUMENT</code></p>

<h1>OSINT Toolkit</h1>

<p>
A practical collection of tools, APIs, and techniques<br>
for open-source research and verification.
</p>

<p>
  <img src="https://img.shields.io/badge/FOCUS-Open_Source_Intelligence-8B5CF6?style=flat-square" alt="Focus: Open Source Intelligence">
  <img src="https://img.shields.io/badge/RESOURCES-Tools_%26_APIs-334155?style=flat-square" alt="Resources: Tools and APIs">
  <img src="https://img.shields.io/badge/WORKFLOW-Research_%26_Verification-334155?style=flat-square" alt="Workflow: Research and Verification">
</p>

<p>
  <a href="#contents">Explore tools</a> ·
  <a href="#web-archives">Web archives</a> ·
  <a href="#research-notes">Research notes</a>
</p>

</div>

---

> **Research with context.** Record sources, compare findings, and distinguish evidence from assumptions.

> **Disclaimer.** This repository is a collection of links to publicly available tools and resources, shared for education, journalism, and security awareness. Inclusion is not an endorsement. Use is at your own responsibility and must comply with applicable law (for example data-protection and criminal law) and the terms of each service. See [Scope, law, and limits](#research-notes). The maintainer is not responsible for third-party content or how the listed tools are used. Pricing and availability may change.

## Start Here

| Starting point | Explore |
|---|---|
| An image or screenshot | [Reverse Image Search](#reverse-image-search) · [EXIF & Metadata](#exif--metadata) |
| A photo or video you are not sure about | [Image & Video Verification](#image--video-verification) · [Geolocation & Imagery](#geolocation--imagery) |
| A username or public profile | [Usernames & Profiles](#usernames--profiles) · [Account History](#social-media--account-history) |
| An email address | [Email Research](#email-research) |
| A webpage that changed or disappeared | [Web Archives](#web-archives) · [Archive APIs](#archive-apis) |
| A phrase, name, or research topic | [Search Engines](#search-engines) · [Search Operators](#google-dorking--search-operators) |
| A company or website | [Business Research](#business--company-research) · [Domains & Infrastructure](#domains--infrastructure) |
| A company, owner, or sanctions question | [Public Registers & Sanctions](#public-registers--sanctions) |
| Documenting and connecting findings | [Analysis & Documentation](#analysis--documentation) |
| Practicing your skills | [Practice & Training](#practice--training) |
| Your own breach exposure | [Breach Intelligence](#breach-intelligence--exposure-monitoring) |

## Contents

- [Search Engines](#search-engines)
- [Google Dorking & Search Operators](#google-dorking--search-operators)
- [Reverse Image Search](#reverse-image-search)
- [Anime and Illustrations](#anime-and-illustrations)
- [Face Search](#face-search)
- [Stock Images and Visual Discovery](#stock-images-and-visual-discovery)
- [EXIF & Metadata](#exif--metadata)
- [Image & Video Verification](#image--video-verification)
- [Geolocation & Imagery](#geolocation--imagery)
- [Usernames & Profiles](#usernames--profiles)
- [Email Research](#email-research)
- [Social Media & Account History](#social-media--account-history)
- [General OSINT Toolkits](#general-osint-toolkits)
- [Search Launchers](#search-launchers)
- [Analysis & Documentation](#analysis--documentation)
- [Business & Company Research](#business--company-research)
- [Public Registers & Sanctions](#public-registers--sanctions)
- [Domains & Infrastructure](#domains--infrastructure)
- [Phone Number Research](#phone-number-research) 
- [Web Archives](#web-archives)
  - [Archive APIs](#archive-apis)
- [Breach Intelligence & Exposure Monitoring](#breach-intelligence--exposure-monitoring)
- [Threat Intelligence](#threat-intelligence)
- [Telegram-Based Resources](#telegram-based-resources)
- [Practice & Training](#practice--training)
- [Research Notes](#research-notes)
- [Credits](#credits)

**Types:** `Web` — browser service · `CLI` — command-line tool · `API` — programmatic interface · `App` — installed application · `Bot` — messenger interface · `Tool` — software project.

Types identify the interface highlighted here; they are not an exhaustive feature list.

**Access:** `Free` — usable without payment (an account may be required) · `Freemium` — free tier with limits, paid upgrade · `Paid` — subscription or purchase required · `Unverified` — pricing could not be confirmed; check the provider. Pricing changes often.

---

## Search Engines

Search public web indexes and compare results across providers.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| Google | General web search with operators for exact phrases, domains, file types, and date ranges. | Web | Free | [Website](https://www.google.com/) |
| Bing | General web search with advanced keywords and filtering options. | Web | Free | [Website](https://www.bing.com/) |
| Brave Search | Web search engine using its own independent search index. | Web | Free | [Website](https://search.brave.com/) |
| DuckDuckGo | Privacy-focused search for webpages, images, and other indexed content. | Web | Free | [Website](https://duckduckgo.com/) |
| Yandex | General web search providing an additional index for cross-checking results. | Web | Free | [Website](https://yandex.com/) |

[Back to contents](#contents)

## Google Dorking & Search Operators

Narrow queries to locate publicly indexed information.

| Operator | Purpose | Example |
|---|---|---|
| `"phrase"` | Search for an exact word or phrase. | `"examplehandle"` |
| `site:` | Restrict results to a domain or URL prefix. | `site:github.com "examplehandle"` |
| `-` | Exclude a word or phrase. | `"examplehandle" -pinterest` |
| `filetype:` | Restrict results to a file type. | `"annual report" filetype:pdf` |
| `after:` | Filter by Google's associated page dates after a specified date. | `"examplehandle" after:2024-01-01` |
| `before:` | Filter by Google's associated page dates before a specified date. | `"examplehandle" before:2025-01-01` |

<details>
<summary><strong>Example queries</strong></summary>

| Purpose | Query |
|---|---|
| Exact username mentions | `"examplehandle"` |
| Name with public context | `"Alex Example" "conference"` |
| GitHub mentions | `site:github.com "examplehandle"` |
| Indexed Reddit pages | `site:reddit.com "examplehandle"` |
| Indexed YouTube pages | `site:youtube.com "examplehandle"` |
| Exact profile phrase | `"an exact phrase from a public bio"` |
| Public PDF documents | `"Alex Example" filetype:pdf` |
| Date range | `"examplehandle" after:2024-01-01 before:2025-01-01` |

</details>

### Search Documentation

| Resource | Description | Type | Access | Links |
|---|---|---|---|---|
| Google Search Help | Search operators and ways to refine results. | Web | Free | [Documentation](https://support.google.com/websearch/answer/2466433?hl=en) |
| Google Advanced Search | Form-based query refinement by words, language, region, domain, and other criteria. | Web | Free | [Website](https://www.google.com/advanced_search) |
| Bing Advanced Search Keywords | Reference for advanced keywords supported by Bing. | Web | Free | [Documentation](https://support.microsoft.com/en-us/bing/advanced-search-keywords) |

[Back to contents](#contents)

## Reverse Image Search

Find image copies, possible sources, and visually related content.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| Google Lens | Visual search for objects, similar images, and related webpages. | Web | Free | [Website](https://lens.google/) |
| Bing Visual Search | Image-based search for related content and visually similar results. | Web | Free | [Website](https://www.bing.com/visualsearch) |
| Yandex Images | Reverse image search for matching and visually similar images. | Web | Free | [Website](https://yandex.com/images/) |
| Baidu Images | Image search with a Chinese interface and image-based search options. | Web | Free | [Website](https://image.baidu.com/) |
| TinEye | Search for image copies and modified versions across indexed webpages. | Web | Freemium | [Website](https://tineye.com/) |
| Copyseeker | Search for image sources and appearances online. | Web | Freemium | [Website](https://copyseeker.net/) |
| Lenso.ai | Reverse image search with categories including duplicates and similar images. | Web | Freemium | [Website](https://lenso.ai/) |
| PicDetective | Reverse image search for matching images and their appearances online. | Web | Free | [Website](https://picdetective.com/) |
| Reversly | Reverse image search using an uploaded photograph. | Web | Unverified | [Website](https://reversly.ai/) |

[Back to contents](#contents)

## Anime and Illustrations

Locate sources for artwork and illustrated media.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| SauceNAO | Source search for artwork, anime, manga, and other indexed images. | Web | Freemium | [Website](https://saucenao.com/) |

[Back to contents](#contents)

## Face Search

Services that search by facial similarity. Similarity alone does not establish identity.

> **Note.** Processing biometric data of other people is regulated in many jurisdictions (e.g. GDPR in the EU). Use these services only for lawful purposes, such as checking your own photos or verifying public-interest material. Do not upload images of private individuals without a valid legal basis.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| PimEyes | Search indexed online photographs for similar facial features. | Web | Freemium | [Website](https://pimeyes.com/) |
| EyeMatch | Face-based image search using an uploaded photograph. | Web | Paid | [Website](https://eyematch.ai/) |
| FaceCheck.ID | Search indexed images and associated webpages by facial similarity. | Web | Freemium | [Website](https://facecheck.id/) |
| FaceOnLive | Online face-search service using an uploaded image. | Web | Freemium | [Website](https://faceonlive.com/) |
| FaceOnLive — Hugging Face Space | Hosted interface for FaceOnLive's online face-search tool. | Web | Free | [Hugging Face](https://huggingface.co/spaces/FaceOnLive/Face-Search-Online) |
| Search4Faces | Face search across selectable collections of profile photographs and avatars. | Web | Unverified | [Website](https://search4faces.com/en/) |
| SurfFace | Face-search service for finding matching photographs online. | Web | Freemium | [Website](https://surfface.com/) |
| FaceSeek | Reverse face search using an uploaded photograph. | Web | Freemium | [Website](https://faceseek.online/) |

[Back to contents](#contents)

## Stock Images and Visual Discovery

Explore stock collections and visual discovery platforms.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| Everypixel | Search stock photography and illustrations across multiple sources. | Web | Freemium | [Website](https://www.everypixel.com/) |
| Pinterest | Discover images, related ideas, and linked webpages. | Web | Free | [Website](https://www.pinterest.com/) |

[Back to contents](#contents)

## EXIF & Metadata

Inspect file metadata for technical and contextual information.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| exif.tools | Online viewer for EXIF and other file metadata. | Web | Free | [Website](https://exif.tools/) |
| ExifHub | Browser-based photo metadata viewer that processes images locally according to the provider. | Web | Free | [Website](https://exifhub.com/exif-viewer/) |
| ExifTool | Read and write metadata in images, videos, documents, and other files. | CLI | Free | [Website](https://exiftool.org/) |

[Back to contents](#contents)

## Image & Video Verification

Check whether an image or video is authentic, manipulated, or reused. Verification tools support a judgement; they do not replace one.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| InVID-WeVerify | Browser plugin for video keyframe extraction, reverse search, metadata, and image forensics. | Tool | Free | [Website](https://www.invid-project.eu/tools-and-services/invid-verification-plugin/) |
| FotoForensics | Error Level Analysis and metadata view for images. | Web | Free | [Website](https://fotoforensics.com/) |
| Forensically | Browser-based image forensics with clone detection, noise analysis, and error level analysis. | Web | Free | [Website](https://29a.ch/photo-forensics/) |
| Google Fact Check Explorer | Search published fact-checks by claim, image, or topic. | Web | Free | [Website](https://toolbox.google.com/factcheck/explorer) |
| YouTube DataViewer (Amnesty) | Extract upload time and thumbnails of YouTube videos for reverse search. | Web | Free | [Website](https://citizenevidence.amnestyusa.org/) |
| Hive AI-Generated Content Detection | Detect likely AI-generated images and video; treat output as a hint, not proof. | Web | Freemium | [Website](https://hivemoderation.com/) |

[Back to contents](#contents)

## Geolocation & Imagery

Determine where and when a photo or video was taken.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| Google Earth | Satellite imagery, historical imagery, 3D views, and measuring tools. | Web · App | Free | [Website](https://earth.google.com/) |
| Mapillary | Crowdsourced street-level imagery. | Web | Free | [Website](https://www.mapillary.com/) |
| KartaView | Open street-level imagery from contributors. | Web | Free | [Website](https://kartaview.org/) |
| Overpass Turbo | Query OpenStreetMap data, e.g. objects with specific tags in an area. | Web | Free | [Website](https://overpass-turbo.eu/) |
| SunCalc | Sun position and shadow direction for a place and time, useful for chronolocation. | Web | Free | [Website](https://www.suncalc.org/) |
| Sentinel Hub EO Browser | Browse Sentinel and other satellite imagery by date. | Web | Freemium | [Website](https://apps.sentinel-hub.com/eo-browser/) |
| Zoom Earth | Near real-time satellite imagery and weather overlays. | Web | Free | [Website](https://zoom.earth/) |
| PeakVisor | Identify mountain peaks and skylines from a location. | Web · App | Freemium | [Website](https://peakvisor.com/) |
| WiGLE | Community database of wireless networks and their approximate locations. | Web · API | Free | [Website](https://wigle.net/) |
| Yandex Maps | Alternative map and imagery source, strong coverage for Russia and neighboring countries. | Web | Free | [Website](https://yandex.com/maps/) |
| Baidu Maps | Alternative map source with coverage of China. | Web | Free | [Website](https://map.baidu.com/) |

[Back to contents](#contents)

## Usernames & Profiles

Discover public accounts and investigate username references across platforms.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| Sherlock | Search for accounts by username across multiple websites. | CLI | Free | [GitHub](https://github.com/sherlock-project/sherlock) |
| Maigret | Username-based profile discovery, public profile information collection, and reporting. | CLI | Free | [GitHub](https://github.com/soxoj/maigret) |
| Blackbird | Search for accounts by username and email across supported platforms. | Tool | Free | [GitHub](https://github.com/antoniaci/blackbird) |
| Investigo | Find usernames and download available account data across supported social platforms. | Tool | Free | [GitHub](https://github.com/tdh8316/Investigo) |
| Linkook | Discover linked social accounts and associated public information from a username. | Tool | Free | [GitHub](https://github.com/JackJuly/linkook) |
| AnalyzeID Username Checker | Check username availability across supported social media sites. | Web | Free | [Website](https://analyzeid.com/username/) |
| Aliens_eye | Username-based account discovery tool. | Tool | Free | [GitHub](https://github.com/BLINKING-IDIOT/Aliens_eye) |
| Stalkie | Username-based profile discovery with confidence scoring and structured results. | Tool | Free | [GitHub](https://github.com/ashendilantha/stalkie) |
| YouTube Handles Fuzz | Check candidate YouTube handles to find matching channels. | Tool | Free | [GitHub](https://github.com/mariosantella/youtube-handles-fuzz) |
| lolarchiver | Platform-specific tools for researching usernames, profile history, and archived activity. | Web | Paid | [Website](https://lolarchiver.com/) |
| WhatsMyName | Community-maintained username-detection data and web interface; useful as a cross-check for other username tools. | Web | Free | [Website](https://whatsmyname.app/) |
| Social Analyzer | Analyze and find a person's profile across many social media and websites, with detection scoring. | Tool | Free | [GitHub](https://github.com/qeeqbox/social-analyzer) |
| Namechk | Check username and domain availability across many services. | Web | Free | [Website](https://namechk.com/) |
| UserSearch | Research usernames, email addresses and phone numbers across public and premium data in one platform. | Web | Freemium | [Website](https://usersearch.com/) |

UserSearch: some username searches need no account; full platform access requires an account, and premium data is paid.

[Back to contents](#contents)

## Email Research

Check where an address is registered, how it is used, and which public data is linked to it. Results show correlation, not ownership.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| holehe | Check whether an email address is registered on many websites without alerting the owner, via password-reset behavior. | CLI | Free | [GitHub](https://github.com/megadose/holehe) |
| GHunt | Gather public information tied to a Google account, such as profile name and public Google service data. | CLI | Free | [GitHub](https://github.com/mxrch/GHunt) |
| EmailRep | Reputation and context for an email address, including age signals, spam and breach flags. | Web · API | Freemium | [Website](https://emailrep.io/) |
| Gravatar | Look up a public Gravatar profile and avatar from an email hash. | Web · API | Free | [Documentation](https://docs.gravatar.com/) |
| Hunter | Find the email pattern used by a company and verify addresses. | Web · API | Freemium | [Website](https://hunter.io/) |
| Epieos | Reverse lookup for email addresses and phone numbers (also listed under Phone Number Research). | Web | Freemium | [Website](https://epieos.com/) |

[Back to contents](#contents)

## Social Media & Account History

Explore public platform content and historical account information.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| memory.lol | Look up historical Twitter/X usernames based on public archives. | API | Free | [Documentation](https://github.com/travisbrown/memory.lol) |
| ShareTrace | Analyze supported share links for exposed account identifiers and metadata. | Tool | Free | [GitHub](https://github.com/hondling/sharetrace) |
| Rosint | Reddit research service for exploring account activity and archived content. | Web | Free | [Website](https://www.rosint.dev/) |
| YouTube Data API | Search for videos, channels, and playlists and retrieve their metadata. | API | Free | [Documentation](https://developers.google.com/youtube/v3) |
| Twitch API | Access Twitch platform data through official authenticated endpoints. | API | Free | [Documentation](https://dev.twitch.tv/docs/api/) |
| Arctic Shift | Reddit archive with search interface and downloadable data dumps for posts and comments. | Web · API | Free | [Website](https://arctic-shift.photon-reddit.com/) |
| PullPush | Reddit search API for historical posts and comments. | API | Free | [Website](https://pullpush.io/) |
| TGStat | Statistics and search for public Telegram channels and posts. | Web | Freemium | [Website](https://tgstat.com/) |
| Telemetr | Analytics and search for public Telegram channels. | Web | Freemium | [Website](https://telemetr.io/) |
| Bluesky API Docs | Public documentation for reading public Bluesky (AT Protocol) data. | API | Free | [Documentation](https://docs.bsky.app/) |
| Mastodon API | Documentation for the Mastodon REST API; public timelines and accounts are readable depending on the instance. | API | Free | [Documentation](https://docs.joinmastodon.org/api/) |
| GitHub REST API | Retrieve public user, organization, repository, and commit metadata. | API | Free | [Documentation](https://docs.github.com/en/rest) |
| Social Searcher | Search public posts across several social networks and the web by keyword. | Web | Freemium | [Website](https://www.social-searcher.com/) |

[Back to contents](#contents)

## General OSINT Toolkits

Software collections covering multiple research tasks.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| E4GL30S1NT | Modular information-gathering toolkit covering usernames, metadata, and network lookups. | Tool | Free | [GitHub](https://github.com/C0MPL3XDEV/E4GL30S1NT) |
| SIGIT | General information-gathering toolkit with multiple reconnaissance modules. | Tool | Free | [GitHub](https://github.com/termuxhackers-id/SIGIT) |

[Back to contents](#contents)

## Search Launchers

Prepare queries and open searches across external sources.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| The OSINT Vault — Multi-Search Launcher | Prepare queries and launch searches across selected platforms. | Web | Free | [Website](https://theosintvault.io/multi-search-launcher) |

[Back to contents](#contents)

## Analysis & Documentation

Preserve evidence, connect findings, and keep notes in a form someone else can follow.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| Maltego | Link analysis and graph visualization with data transforms; a Community Edition exists. | App | Freemium | [Website](https://www.maltego.com/) |
| SpiderFoot | Automated OSINT collection and correlation; open-source edition and hosted version available. | Tool | Freemium | [Website](https://www.spiderfoot.net/) |
| Recon-ng | Modular reconnaissance framework with a Metasploit-like interface. | CLI | Free | [GitHub](https://github.com/lanmaster53/recon-ng) |
| Gephi | Graph visualization and exploration for relationship data. | App | Free | [Website](https://gephi.org/) |
| Obsidian | Linked markdown notes, well suited for case files. | App | Free (personal) | [Website](https://obsidian.md/) |
| CherryTree | Hierarchical note-taking application with rich text and code. | App | Free | [Website](https://www.giuspen.net/cherrytree/) |
| SingleFile | Save a complete webpage as a single HTML file from your browser. | Tool | Free | [GitHub](https://github.com/gildas-lormeau/SingleFile) |
| ArchiveWeb.page | Browser extension to capture interactive pages into WACZ archives. | Tool | Free | [Website](https://archiveweb.page/) |
| Hunchly | Browser-based case documentation that auto-captures pages with hashes and timestamps. | App | Paid | [Website](https://www.hunch.ly/) |

<details>
<summary><strong>Case log template</strong></summary>

| # | Finding | Source URL | Archive URL | Captured (UTC) | Confidence | Notes |
|---|---|---|---|---|---|---|
| 1 | | | | | Confirmed / Probable / Unverified | |

Confidence is about your evidence, not your belief. Record how a finding was verified and which independent sources agree.

</details>

[Back to contents](#contents)

## Business & Company Research

Research companies and the public records associated with them.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| OpenCorporates API | Search company records and retrieve structured corporate and registry information. | API | Freemium | [Documentation](https://api.opencorporates.com/documentation/API-Reference) |

[Back to contents](#contents)

## Public Registers & Sanctions

Official and open records for companies, officers, insolvencies, and sanctions. Registers are among the most reliable sources in this list.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| Handelsregister | German commercial register search; viewing documents can incur a small fee. | Web | Freemium | [Website](https://www.handelsregister.de/) |
| Unternehmensregister | German central company portal with register entries and publications. | Web | Freemium | [Website](https://www.unternehmensregister.de/) |
| Bundesanzeiger | German official gazette, including annual accounts and company announcements. | Web | Free | [Website](https://www.bundesanzeiger.de/) |
| Insolvenzbekanntmachungen | Official German insolvency notices. | Web | Free | [Website](https://neu.insolvenzbekanntmachungen.de/) |
| North Data | Aggregates German and European register data and shows relationships between companies and officers. | Web | Freemium | [Website](https://www.northdata.de/) |
| GLEIF LEI Search | Search Legal Entity Identifiers and ownership relationships of legal entities. | Web · API | Free | [Website](https://search.gleif.org/) |
| OpenSanctions | Consolidated sanctions lists and politically exposed persons data. | Web · API | Free (non-commercial) · Paid (commercial) | [Website](https://www.opensanctions.org/) |
| OCCRP Aleph | Searchable archive of documents, leaks, and public records for investigations. | Web | Free (account) | [Website](https://aleph.occrp.org/) |
| ICIJ Offshore Leaks Database | Entities and officers from the Panama, Paradise, and Pandora Papers and related investigations. | Web | Free | [Website](https://offshoreleaks.icij.org/) |
| DENIC WHOIS | Registration data for .de domains. | Web | Free | [Website](https://www.denic.de/service/whois-service/) |

[Back to contents](#contents)

## Domains & Infrastructure

Investigate websites, domain relationships, and recorded web activity.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| Host.io | Retrieve domain information and relationships between websites. | Web · API | Freemium | [Website](https://host.io/) · [Documentation](https://host.io/docs) |
| urlscan.io | Search existing website scans and inspect recorded requests, page content, and infrastructure. | Web · API | Freemium | [Website](https://urlscan.io/) · [Documentation](https://urlscan.io/docs/api/) |

[Back to contents](#contents)

## Phone Number Research

Research phone-number metadata, associated accounts, public directory listings, and community reports.

> **Note.** Phone numbers are personal data. Account-existence checks (such as WhatsApp lookups) can be misused for profiling or harassment. Use them only for lawful purposes, e.g. verifying your own contacts or authorized research.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| PhoneInfoga | Phone-number research framework combining basic metadata with configurable external APIs, directories, and search engines. | CLI · Web · API | Free | [GitHub](https://github.com/sundowndev/phoneinfoga) |
| PhoneNumber-OSINT | Python command-line tool for gathering phone-number information, with setup instructions for Linux and Termux. | CLI | Free | [GitHub](https://github.com/spider863644/PhoneNumber-OSINT) |
| Epieos | Reverse lookup for phone numbers and email addresses to discover associated accounts on supported services. | Web | Freemium | [Website](https://epieos.com/) |
| 2Chat WhatsApp Checker | Check whether a phone number is associated with a WhatsApp account. | Web · API | Freemium | [Website](https://2chat.co/tools/whatsapp-checker) |
| Twilio Lookup | Validate phone numbers and retrieve additional metadata, such as line type and carrier, through supported data packages. | API | Paid | [Documentation](https://www.twilio.com/docs/lookup/v2-api) |
| Numverify | Validate international phone numbers and retrieve formatting, country, carrier, and line-type information. | API | Freemium | [Website](https://numverify.com/) |
| Veriphone | Validate and format phone numbers and retrieve country, carrier, and phone-type information. | Web · API | Freemium | [Website](https://veriphone.io/) |
| Das Telefonbuch — Reverse Lookup | Search German public directory entries by phone number where reverse lookup is permitted. | Web | Free | [Website](https://www.dastelefonbuch.de/R%C3%BCckw%C3%A4rts-Suche) |
| AnyWho | US people-search service with name-based search and reverse phone lookup. | Web | Free | [Website](https://www.anywho.com/) |
| tellows | Look up community ratings and reports about telephone numbers, including reported spam and unwanted calls. | Web | Free | [Website](https://www.tellows.de/) |

[Back to contents](#contents)

## Web Archives

Find historical webpages, preserve web content, and retrieve archived data.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| Wayback Machine | Browse archived websites and individual pages by URL and capture date. | Web | Free | [Website](https://web.archive.org/) |
| Wayback Machine — Save Page Now | Submit a webpage for capture in the Wayback Machine. | Web | Free | [Website](https://web.archive.org/save/) |
| archive.today | Save webpage snapshots and look up existing captures by URL; also available through archive.ph. | Web | Free | [Website](https://archive.ph/) |
| Ghostarchive | Preserve public webpages as snapshots, including video from supported websites. | Web | Free | [Website](https://ghostarchive.org/) |
| Arquivo.pt | Search archived webpages by text or URL, focusing on Portuguese content with additional international coverage. | Web | Free | [Website](https://arquivo.pt/) |
| ArchiveBox | Open-source, self-hosted software for preserving webpages and managing a searchable archive. | Tool | Free | [Website](https://archivebox.io/) |
| ArchiveBox App | Client for iPhone, iPad, and Mac to submit URLs, browse saved pages, and manage a connected ArchiveBox server's collection. | App | Free | [Website](https://app.archivebox.io/) |
| Go Get Crawl | Find archived URLs and download files from Wayback Machine and Common Crawl, with date and file-type filters; also available as a Go package. | CLI | Free | [GitHub](https://github.com/karust/gogetcrawl) |

### Archive APIs

Query web archives and digital collections programmatically.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| Wayback Machine APIs | Query captures, check snapshot availability, and filter records through the Availability, CDX, and Memento interfaces. | API | Free | [Documentation](https://archive.org/help/wayback_api.php) |
| Archive-It CDX/C API | Search and filter archived capture records across Archive-It collections. | API | Unverified | [Documentation](https://support.archive-it.org/hc/en-us/articles/115001790023-Access-Archive-It-s-Wayback-index-with-the-CDX-C-API) |
| Arquivo.pt API | Search archived webpages by text or URL and retrieve capture metadata and preserved version histories. | API | Free | [Documentation](https://github.com/arquivo/pwa-technologies/wiki/Arquivo.pt-API) |
| Trove API | Search collections and retrieve metadata for newspapers, books, photographs, maps, and other materials. | API | Free | [Documentation](https://trove.nla.gov.au/about/create-something/using-api) |
| Library of Congress APIs | Retrieve structured search results, collection information, and metadata for digitized materials. | API | Free | [Documentation](https://www.loc.gov/apis/) |

[Back to contents](#contents)

## Breach Intelligence & Exposure Monitoring

Resources for reviewing your own data-breach exposure and supporting authorized security research.

> **Note.** Several services below index data from leaks and breaches. Use them only to check your own exposure or for authorized security research. Do not use leaked credentials or personal data of others to access accounts, to profile people, or to publish. Possessing or distributing such data can be a criminal offense in some countries. Availability and legality of individual services may change.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| DeHashed | Breach-data search, exposure monitoring, and API access. | Web · API | Paid | [Website](https://dehashed.com/) |
| Have I Been Pwned | Email breach checks and exposure notifications. | Web | Freemium | [Website](https://haveibeenpwned.com/) |
| Snusbase | Searchable breach-data service for investigating exposure records. | Web | Paid | [Website](https://snusbase.com/) |
| CheckLeaked | Data-breach search and exposure checks. | Web | Freemium | [Website](https://checkleaked.cc/) |
| OSINTLeak | Breach intelligence and stealer-log search platform. | Web | Freemium | [Website](https://osintleak.com/) |
| 0t.rocks | Dataset-search resource also known as Zero Trust Search Engine. | Web | Free | [Website](https://search.0t.rocks/) |
| GhostProject | Breach-data search resource focused on leaked credential exposure. | Web | Freemium | [Website](https://ghostproject.fr/) |

[Back to contents](#contents)

## Threat Intelligence

Investigate technical indicators and consult threat-research resources.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| Threat Actor Username Search | Username-search resource focused on threat-actor research. | Web | Unverified | [Website](https://threatactorusernames.com/) |
| VirusTotal | Retrieve security analysis and reputation information for files, URLs, domains, and IP addresses. | Web · API | Freemium | [Website](https://www.virustotal.com/) · [Documentation](https://docs.virustotal.com/reference/overview) |

[Back to contents](#contents)

## Telegram-Based Resources

Research interfaces and resources associated with Telegram.

> **Note.** The origin of data behind some bots is unclear and may include leaked or unlawfully collected data. Treat results with caution, verify independently, and follow applicable law.

| Tool | Description | Type | Access | Links |
|---|---|---|---|---|
| EuroNJ OSINT Bot | Telegram bot providing an interface for OSINT queries. | Bot | Unverified | [Telegram](https://t.me/euronjsearch_bot) |
| People Research Bot | Telegram bot presented as a people-research resource. | Bot | Unverified | [Telegram](https://t.me/aE_researchBot) |
| BotsArchive API | Look up Telegram bots by username to retrieve their BotsArchive database IDs. | API | Free | [Documentation](https://botsarchive.com/docs.html) |

[Back to contents](#contents)

## Practice & Training

Build skills on legal, prepared material.

| Resource | Description | Type | Access | Links |
|---|---|---|---|---|
| Trace Labs | OSINT CTF events focused on missing persons, with a community and learning material. | Web | Free | [Website](https://www.tracelabs.org/) |
| Bellingcat Online Investigation Toolkit | Curated tool list and guides from Bellingcat. | Web | Free | [Website](https://bellingcat.gitbook.io/toolkit/) |
| Verification Handbook | Free handbooks on verifying digital content and investigating. | Web | Free | [Website](https://verificationhandbook.com/) |
| OSINT Framework | Directory of OSINT resources organized as a tree. | Web | Free | [Website](https://osintframework.com/) |
| TryHackMe | Guided learning rooms, including OSINT and investigation topics. | Web | Freemium | [Website](https://tryhackme.com/) |
| GeoGuessr | Practice reading landscapes, signs, and infrastructure to find locations. | Web | Freemium | [Website](https://www.geoguessr.com/) |
| Gralhix | OSINT and geolocation exercises and write-ups. | Web | Free | [Website](https://gralhix.com/) |

[Back to contents](#contents)

---

## Research Notes

Expand a topic for practical guidance on searching, interpreting, and documenting results.

<details>
<summary><strong>01 · Search engines and operators</strong></summary>

- Use multiple engines because their indexes and rankings differ.
- Start with a simple query, then add operators gradually.
- Do not insert a space between an operator and its value: use `site:example.com`.
- Operator support and interpretation vary between engines.
- Search-engine date filters do not reliably establish when content was originally published.
- Search snippets may be outdated. Open the source page to confirm context.
- Domain filters narrow indexed results; they do not provide a complete search of a platform.
- Missing results do not establish that content never existed.

</details>

<details>
<summary><strong>02 · Image search workflow</strong></summary>

1. Start with the highest-quality original image available.
2. Create a separate copy and remove screenshot borders or app interface elements.
3. Search using multiple engines.
4. Try the full image and relevant crops.
5. Try a horizontally mirrored version if needed.
6. Search additional photos separately.
7. Open source pages and check the surrounding context.

</details>

<details>
<summary><strong>03 · Image preparation and metadata</strong></summary>

- Always search the original image first.
- Try crops or background removal as additional variants; backgrounds can contain useful matching details.
- AI enhancement can invent details and reduce matching accuracy. Do not treat enhanced details as evidence.
- Metadata may contain camera information and timestamps, but can be missing, modified, or stripped by platforms.
- Social media platforms and messaging apps often strip EXIF metadata or re-encode images. Metadata analysis may therefore provide little information about the original capture.
- Files sent as original documents may retain metadata, depending on the service and settings.
- Missing EXIF data is not evidence of manipulation.
- Preserve the original file and edit copies only.

</details>

<details>
<summary><strong>04 · Interpreting image results</strong></summary>

- No matches do not prove that an image is original or a profile is authentic.
- A reused image does not establish who owns it or controls an account.
- Facial similarity is not proof of identity.
- Publication dates, indexing dates, and capture dates are different.
- The earliest result found is not necessarily the original source.
- Image quality and visual style alone cannot reliably establish a photo's age.
- Pinterest pins and other reposts may lead to intermediate sources rather than the original publication.
- Private content is generally unavailable to public search engines.

</details>

<details>
<summary><strong>05 · Username and account verification</strong></summary>

- Matching usernames do not prove that accounts belong to the same person.
- Availability checks and account-discovery tools can produce false positives and false negatives.
- Confirm results by opening source profiles and reviewing their public context.
- Usernames can change or be reassigned. Record timestamps and platform account IDs where available.
- Distinguish confirmed findings from assumptions and unresolved matches.

</details>

<details>
<summary><strong>06 · Historical records</strong></summary>

- Archive coverage is incomplete. Missing history does not prove that an account or post never existed.
- An observation or indexing date is not necessarily the date a profile changed.
- Historical information may no longer describe the current account holder.
- Record source URLs and access dates when documenting findings.

</details>

<details>
<summary><strong>07 · Web archive research</strong></summary>

- Archives can reveal deleted or changed content only if a relevant capture exists.
- A capture date is not necessarily the publication or modification date.
- Missing snapshots do not prove that a page never existed.
- Login requirements and dynamic content can prevent complete captures, particularly on social media.
- Images, embedded media, and linked pages may be missing or come from different capture dates.
- Check the timestamp and destination URL when navigating between archived pages.
- Record the original URL, archive URL, capture timestamp, and access date.
- Self-hosted archiving preserves content collected by your instance; it does not automatically provide historical captures from before collection began.

</details>

<details>
<summary><strong>08 · Breach data and threat intelligence</strong></summary>

- Breach records may be outdated, duplicated, misattributed, or fabricated.
- Dataset size does not establish accuracy, uniqueness, or coverage.
- A matching record alone does not establish identity or current account ownership.
- A username appearing in a threat-intelligence database does not establish wrongdoing by its current holder.
- Use breach services to assess your own exposure or conduct authorized security research.

</details>

<details>
<summary><strong>09 · APIs and technical context</strong></summary>

- Check authentication requirements, permissions, quotas, and supported endpoints before integrating an API.
- An API provides access to its supported data; it does not automatically expose all platform content.
- Phone-number validation and carrier metadata do not establish the current user's identity.
- Shared hosting, redirects, and similar domain metadata alone do not establish common ownership.
- Record request parameters and retrieval times when documenting API-derived findings. Keep API keys out of reports and repositories.

</details>

<details>
<summary><strong>10 · Repository notes</strong></summary>

- Inclusion is not an endorsement.
- Features, availability, pricing, and API access requirements may change.
- Review privacy practices before uploading images or submitting personal information.
- Keep personal search-result links, credentials, and sensitive material out of this repository.

</details>

<details>
<summary><strong>11 · Email research</strong></summary>

- A registered account for an address does not show who uses it today. Addresses are reassigned, shared, and abandoned.
- Registration checks can produce false positives and false negatives; confirm in context.
- Company email patterns point to how an organization names mailboxes. They do not confirm that a person holds one.
- Avoid actions that notify the account owner or trigger password resets on accounts that are not yours.

</details>

<details>
<summary><strong>12 · Geolocation and chronolocation</strong></summary>

- Combine independent clues: terrain, buildings, signs, vegetation, road markings, shadows, and weather.
- A single matching landmark is a lead, not a location. Look for several features that agree.
- Satellite and street-level imagery can be years old; check the capture date.
- Sun-position tools estimate time of day from shadows; accuracy depends on measurement quality.
- Document every step so another person can reproduce the result.

</details>

<details>
<summary><strong>13 · Verification and public records</strong></summary>

- Forensic indicators such as Error Level Analysis can flag areas worth examining. They do not prove manipulation.
- AI-image detectors are unreliable in both directions; do not use a score as evidence.
- Registers are authoritative for what was filed, not for what is true today. Check the filing date.
- Name matches in registers are common; confirm with a second identifier such as an address or registration number.
- Sanctions and PEP entries have specific criteria. A name match is a prompt for review, not a finding.

</details>

<details>
<summary><strong>14 · Scope, law, and limits</strong></summary>

- Work with publicly available information and document why you are researching a person.
- Being public does not mean being free to compile, publish, or act on. Collection and aggregation of personal data can fall under data-protection law (e.g. GDPR in the EU).
- Do not impersonate others, contact subjects under false pretenses, or access accounts and systems without permission.
- Do not publish private details of third parties. Check whether a finding serves a purpose before sharing it.
- Treat people-search and face-search services with extra care: review legality, accuracy, and potential for harm before using them.

</details>

<details>
<summary><strong>15 · Operational hygiene and your own footprint</strong></summary>

- Use separate browser profiles or a VM for research; do not log into research accounts with personal credentials.
- Be aware that some tools notify the profile owner (story views, profile visits, password-reset emails).
- Search for yourself regularly: your name, usernames, and email addresses.
- Review search-engine removal options and data-broker opt-outs where available.

</details>

[Back to contents](#contents)

## Credits

- [APIs for OSINT — cipher387](https://github.com/cipher387/API-s-for-OSINT): a discovery source for selected API resources in this collection.
- [Bellingcat Online Investigation Toolkit](https://bellingcat.gitbook.io/toolkit/): a reference for investigative tools and methods.
- [OSINT Framework](https://osintframework.com/): a directory of OSINT resources.
- [Verification Handbook](https://verificationhandbook.com/): guidance on verifying digital content.
- The linked projects and their documentation provide the underlying tools and technical references.

---

<div align="center">
<sub>Discover sources. Verify context. Document findings.</sub>
</div>
