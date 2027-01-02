# Source watchlist (Report B)

Only sources that were **actually tested** are listed. Status is what worked on the date shown. Nothing here needs a login, a paid API or a new service.
Update the **Yield** table every run (see the bottom). After 3–4 weeks, cut sources that produce nothing and spend the searches on the ones that produce picks.

## Channel A: original posts and videos

### Feeds scanned by `python3 shared/tools/feeds.py 7` (tested 2026-11-03 from the owner's PC)
Reddit RSS gives titles, links and dates, **not** vote or comment counts (Reddit refuses its JSON to scripts; don't work around it). **Reddit rate-limits hard**: in the 3 Nov test, 15 of 18 subreddit feeds returned 429. So the scanner reads only the 6 best subreddits, 45 seconds apart (~5 minutes). Swap one in and out each week from the rotation list.
- feed: https://www.reddit.com/r/nottheonion/top/.rss?t=week | r/nottheonion (absurd real news; 3 Nov: robot hit-and-run, riot-proof glass, Cheesecake Factory, Chili's)
- feed: https://www.reddit.com/r/LivestreamFail/top/.rss?t=week | r/LivestreamFail (streamers vs businesses; had Lacy/Zauo in its top 5)
- feed: https://www.reddit.com/r/OutOfTheLoop/top/.rss?t=week | r/OutOfTheLoop (explains what's blowing up)
- feed: https://www.reddit.com/r/TikTokCringe/top/.rss?t=week | r/TikTokCringe (original viral TikToks)
- feed: https://www.reddit.com/r/smallbusiness/top/.rss?t=week | r/smallbusiness
- feed: https://www.reddit.com/r/singapore/top/.rss?t=week | r/singapore (local news links; 3 Nov: coconut-shake shop)
- feed: https://trends.google.com/trending/rss?geo=US | Google Trends US
- feed: https://trends.google.com/trending/rss?geo=GB | Google Trends UK
- feed: https://trends.google.com/trending/rss?geo=SG | Google Trends Singapore
- feed: https://trends.google.com/trending/rss?geo=JP | Google Trends Japan
- feed: https://trends.google.com/trending/rss?geo=KR | Google Trends Korea

Rotation (not scanned by default): r/PublicFreakout · r/KitchenConfidential · r/TalesFromRetail · r/MaliciousCompliance · r/assholedesign · r/Entrepreneur (3 Nov: only advice threads, no events) · r/japan · r/korea · r/China · r/unitedkingdom · r/australia.
Google Trends daily feeds are mostly sport and politics (3 Nov: nothing usable for B). Use them to **confirm** interest in a candidate, not to discover.

### Searched with the WebSearch tool (works in the cloud)
- **x.com**: returns original posts (aggregator accounts like @InternetH0F, @Dexerto, @TMZ, @ChipGotIt_ surface clips within hours). Domain filter works.
- **tiktok.com**: returns videos and "discover" pages; no view counts in results.
- **youtube.com**: returns videos and Shorts; news-clip channels (香港01, Global Times) carry Asian footage.
- **douyin.com**: returns Chinese originals (found Liu Yuxin's Mo's Chicken video page).
- **reddit.com: REFUSED by WebSearch** (domain not accessible; `site:reddit.com` returns nothing). Use the RSS feeds above instead.
- **instagram.com**: rarely returned by search. Open known posts through the embed page (`/p/<id>/embed/captioned/`) in the built-in browser.

### Audience numbers we can actually read (from the owner's PC)
| Source | What we get | How |
|---|---|---|
| X | likes, reply count, date, media type | `cdn.syndication.twimg.com/tweet-result?id=<id>&token=4` (public embed data) |
| YouTube | views, upload date, channel | the public watch page (`"viewCount"`) |
| Instagram | likes (as shown on the embed) | embed page in the built-in browser |
| TikTok | author and title only, **no views** | `tiktok.com/oembed?url=` |
| Reddit | titles, links, dates, **no votes** | RSS |
| Google Trends | trending terms + approximate searches, per country | daily RSS |
TikTok Creative Center and Reddit JSON were tested and refused (redirect/403). Not used.

## Channel B: original local reporting (WebSearch, domain filter)
Tested and productive (produced a pick or a strong candidate): sixthtone.com · scmp.com · globaltimes.cn · dexerto.com · koreaherald.com · koreatimes.co.kr · view.asiae.co.kr · en.nocutnews.co.kr · mothership.sg · ibtimes.co.uk · today.com · weartv.com/wkrg.com (local TV).
Tested and working, not yet productive: nbcnews.com · cbsnews.com · abcnews.go.com · foxbusiness.com · dailydot.com · futurism.com · 404media.co · sfgate.com · inc.com · entrepreneur.com · modernretail.co · glossy.co · retaildive.com · restaurantbusinessonline.com · nrn.com · soranews24.com · japantoday.com · koreajoongangdaily.joins.com · koreabizwire.com · abc.net.au · stuff.co.nz · nzherald.co.nz · thethaiger.com · kr-asia.com · hk01.com.
Chinese-language (search in Chinese, no domain filter): 极目新闻 ctdsb.net · 香港01 · 新京报 bjnews.com.cn · 36kr · 每日经济新闻 nbd.com.cn · 中华网 · 网易 163.com.
Refused by the search tool's domain filter (search without a filter): reddit.com · straitstimes.com · smh.com.au · 9news.com.au · asahi.com · eater.com · foodandwine.com · nypost.com · bbc · guardian · businessinsider.

### Front pages (read with WebFetch for the past 7 days; tested 2026-11-03)
Productive or promising: sixthtone.com (home) · scmp.com/news/people-culture/trending-china (list works; article pages 403) · globaltimes.cn/china/society/index.html · ctdsb.net (Jimu, Chinese) · j-cast.com (Japanese) · soranews24.com · dexerto.com/food/ · mothership.sg · koreatimes.co.kr/southkorea/society.
Working, nothing usable yet: nlab.itmedia.co.jp (consumer listicles) · thestandard.com.hk · hk01.com zone pages · taiwannews.com.tw · worldofbuzz.com · e.vnexpress.net/news/trend · thethaiger.com/hot-news.
Unreachable: whatsonweibo.com · unseen-japan.com · insight.co.kr · toutiao.com · mrjjxw.com (DNS) · japantoday.com (Akamai block) · koreajoongangdaily (refused) · tophub.today (403) · koreaherald list URL (404; find the right section URL).
Refused by the search tool's domain filter (3 Nov): mainichi.jp · news.com.au · 7news.com.au · threads.net · UK regional papers (Manchester Evening News, Liverpool Echo, WalesOnline, Birmingham Mail, Chronicle Live, Irish Mirror, Independent.ie).

## Yield (stories per source per week)
One row per run. Count where each story was **first found**, not where it was verified. Picks = cards rated ≥ 8.5; owner RUN = the owner's verdict.

| Week | Source | Candidates found | Cards shown | Picks | Owner RUN |
|---|---|---|---|---|---|
| 2026-W45 | Sixth Tone / SCMP / Global Times (B) | 6 | 2 | 2 | 2 (Mo's, Xibei) |
| 2026-W45 | Dexerto (B) | 2 | 1 | 1 | 1 (Lacy/Zauo) |
| 2026-W45 | Korea Herald / Korea Times / Asiae / Nocut (B) | 5 | 2 | 1 | 0 |
| 2026-W45 | Mothership (B) | 6 | 2 | 0 | 0 |
| 2026-W45 | TODAY / NBC / CBS local / local TV (B) | 10 | 4 | 0 | 0 |
| 2026-W45 | Chinese-language outlets: Jimu, HK01, NBD, Beijing News (B) | 4 | 0 | 0 | 0 (but found Mo's Chicken's October third act) |
| 2026-W45 | r/nottheonion RSS (A) | 5 | 0 | 0 | 0 |
| 2026-W45 | r/LivestreamFail RSS (A) | 1 (Lacy, already found) | 0 | 0 | 0 |
| 2026-W45 | r/singapore RSS (A) | 1 | 0 | 0 | 0 |
| 2026-W45 | X via search + embed data (A) | 10 | 0 | 0 | 0 (but gave Lacy's original clips + engagement) |
| 2026-W45 | TikTok via search (A) | 4 | 0 | 0 | 0 |
| 2026-W45 | YouTube / Bilibili / Douyin via search (A) | 6 | 0 | 0 | 0 (but gave Mo's original + HK01 clip) |
| 2026-W45 | Google Trends RSS (A) | 0 | 0 | 0 | 0 |
| 2026-W45 (r6) | Front pages of proven outlets: Sixth Tone, Global Times, SCMP list, Jimu, J-CAST, Korea Times, Mothership (B) | 11 | 1 (B-19) | 0 | pending |
| 2026-W45 (r6) | Chinese-language search → udn / HK01 (B) | 1 | 1 (B-20) | 0 | pending |
| 2026-W45 (r6) | Narrative-pattern searches, 4 languages | 2 (both old) | 0 | 0 | 0 |
| 2026-W45 (r6) | Reddit RSS + Trends RSS (A) | 1 | 0 | 0 | 0 |
| 2026-W45 (4 Nov) | Korean-language narrative-pattern search → Asiae / MT / Hankyung / Korea Herald (B) | 1 | 1 | 0 | pending |
| 2026-W45 (4 Nov) | English pattern search (AI chatbot) → Jalopnik / The Drive / Carscoops (B) | 1 | 1 | 0 | pending |
| 2026-W45 (4 Nov) | Chinese-language search → China Times / ETtoday / The Paper / Sina (B) | 5 | 0 | 0 | pending |
| 2026-W45 (4 Nov) | Global Times / Sixth Tone / SCMP via domain search (B; front pages unreachable) | 4 | 0 | 0 | pending |
| 2026-W45 (4 Nov) | Mothership via domain search (B) | 3 | 0 | 0 | pending |
| 2026-W45 (4 Nov) | Dexerto / Futurism / SFGATE via domain search (B) | 3 | 0 | 0 | pending |
| 2026-W45 (4 Nov) | Japanese / German / India pattern searches | 6 | 0 | 0 | pending |
| 2026-W45 (4 Nov) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | pending |
| 2026-W45 (4 Nov) | YouTube search for footage (A) | 0 (gave B-1 footage) | 0 | 0 | pending |
| 2026-W45 (5 Nov) | English narrative-pattern searches (theft, apology, review lawsuit) | 4 | 2 | 0 | pending |
| 2026-W45 (5 Nov) | Korea Herald / Korea Times / Asiae (B) | 4 | 0 | 0 | pending |
| 2026-W45 (5 Nov) | Chinese pattern searches (simplified + traditional) | 4 | 0 | 0 | pending |
| 2026-W45 (5 Nov) | Sixth Tone / SCMP via domain search (B) | 4 | 0 | 0 | pending |
| 2026-W45 (5 Nov) | Dexerto / Mothership / SoraNews24 via domain search (B) | 5 | 0 | 0 | pending |
| 2026-W45 (5 Nov) | Japanese pattern searches | 0 | 0 | 0 | pending |
| 2026-W45 (5 Nov) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | pending |
| 2026-W46 (11 Nov) | Japanese narrative-pattern search (炎上 謝罪) → coki / FNN / NTV (B) | 1 | 1 | 0 | pending |
| 2026-W46 (11 Nov) | Dexerto via domain search (B) | 5 | 1 | 0 | pending |
| 2026-W46 (11 Nov) | Mothership via domain search (B) | 6 | 0 | 0 | pending |
| 2026-W46 (11 Nov) | Sixth Tone / SCMP / Global Times via domain search (B) | 2 | 0 | 0 | pending |
| 2026-W46 (11 Nov) | Korea Herald / Korea Times / Asiae / SoraNews24 via domain search (B) | 1 | 0 | 0 | pending |
| 2026-W46 (11 Nov) | ABC AU / NZ Herald / Stuff via domain search (B) | 3 | 0 | 0 | pending |
| 2026-W46 (11 Nov) | Chinese pattern searches (simplified + traditional) | 5 | 0 | 0 | pending |
| 2026-W46 (11 Nov) | Korean pattern searches | 2 | 0 | 0 | pending |
| 2026-W46 (11 Nov) | English pattern searches (theft, AI, "stop coming") | 4 | 0 | 0 | pending |
| 2026-W46 (11 Nov) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | pending |
| 2026-W46 (12 Nov) | Chinese pattern searches (simplified + traditional) → The Paper / CNR / Guangming / Jiemian (B) | 6 | 1 | 1 | pending |
| 2026-W46 (12 Nov) | Korea Herald / Korea Times / SCMP / SoraNews24 via domain search (B) | 3 | 1 | 0 | pending |
| 2026-W46 (12 Nov) | Dexerto / Mothership / Today / SFGATE / Daily Dot via domain search (B) | 4 | 0 | 0 | pending |
| 2026-W46 (12 Nov) | NBC / Fox Business / Inc / IBTimes via domain search (B) | 1 | 0 | 0 | pending |
| 2026-W46 (12 Nov) | ABC AU / NZ Herald / Stuff / Thaiger via domain search (B) | 2 | 0 | 0 | pending |
| 2026-W46 (12 Nov) | Japanese pattern searches | 2 | 0 | 0 | pending |
| 2026-W46 (12 Nov) | Korean pattern searches | 2 | 0 | 0 | pending |
| 2026-W46 (12 Nov) | English pattern searches (Facebook post, AI refund, theft) | 5 | 0 | 0 | pending |
| 2026-W46 (12 Nov) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | pending |
| 2026-W47 (18 Nov) | Chinese pattern searches (simplified + traditional) → The Paper / Huxiu / Cover News (B) | 6 | 1 | 0 | pending |
| 2026-W47 (18 Nov) | Japanese pattern searches (店主 炎上 謝罪) → J-CAST / coki / Livedoor (B) | 4 | 1 | 0 | pending |
| 2026-W47 (18 Nov) | Korean pattern searches | 4 | 0 | 0 | pending |
| 2026-W47 (18 Nov) | English pattern searches (AI, theft, apology) | 6 | 0 | 0 | pending |
| 2026-W47 (18 Nov) | Dexerto / Today / SFGATE / Daily Dot / NBC / Fox local via domain search (B) | 4 | 0 | 0 | pending |
| 2026-W47 (18 Nov) | Mothership / SoraNews24 / Korea Times / Sixth Tone / SCMP via domain search (B) | 0 | 0 | 0 | pending |
| 2026-W47 (18 Nov) | German pattern search | 1 (old) | 0 | 0 | 0 |
| 2026-W47 (18 Nov) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | pending |
| 2026-W47 (19 Nov) | English pattern searches (TikTok backlash, defamation) → SmartCompany / NZ Herald / RNZ (B) | 5 | 1 | 0 | pending |
| 2026-W47 (19 Nov) | Traditional Chinese pattern searches → LTN / Yahoo TW / Mirror Media (B) | 1 | 1 | 0 | pending |
| 2026-W47 (19 Nov) | Simplified Chinese pattern searches | 2 (both already shown) | 0 | 0 | pending |
| 2026-W47 (19 Nov) | Japanese pattern searches | 2 (both already shown) | 0 | 0 | pending |
| 2026-W47 (19 Nov) | Korean pattern searches | 1 | 0 | 0 | pending |
| 2026-W47 (19 Nov) | Mothership / Dexerto / Today / SFGATE / Daily Dot via domain search (B) | 7 | 0 | 0 | pending |
| 2026-W47 (19 Nov) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | pending |
| 2026-W48 (25 Nov) | Dexerto / Today / Daily Dot via domain search (B) | 6 | 1 | 0 | pending |
| 2026-W48 (25 Nov) | Mothership / Korea Herald / Korea Times / J-CAST / The Paper via domain search (B) | 8 | 0 | 0 | pending |
| 2026-W48 (25 Nov) | English pattern searches (owner video backlash) → The Nightly / Breslin (B) | 4 | 1 | 0 | pending |
| 2026-W48 (25 Nov) | Simplified Chinese pattern searches → Hongcan / The Paper / GMW (B) | 2 | 1 | 0 | pending |
| 2026-W48 (25 Nov) | Japanese pattern searches → hashout.jp | 2 | 0 | 0 | pending |
| 2026-W48 (25 Nov) | Korean / Traditional Chinese pattern searches | 1 | 0 | 0 | pending |
| 2026-W48 (25 Nov) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | pending |
| 2026-W48 (26 Nov) | The Paper / Sina (ZH simplified pattern + outlet) (B) | 4 | 1 | 0 | pending |
| 2026-W48 (26 Nov) | ETtoday / LTN / UDN / TVBS / SETN (ZH traditional) (B) | 4 | 1 | 0 | pending |
| 2026-W48 (26 Nov) | Dexerto / Today / Daily Dot / NBC via domain search (B) | 5 | 0 | 0 | pending |
| 2026-W48 (26 Nov) | Mothership / Korea Herald / J-CAST via domain search (B) | 5 | 0 | 0 | pending |
| 2026-W48 (26 Nov) | English / Japanese / Korean pattern searches | 7 | 0 | 0 | pending |
| 2026-W48 (26 Nov) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | pending |
| 2026-W48 (27 Nov) | The Paper / Sina / 163 / Sohu (ZH simplified pattern + outlet) (B) | 5 | 1 | 0 | pending |
| 2026-W48 (27 Nov) | ETtoday / LTN / UDN / TVBS / SETN (ZH traditional) (B) | 2 | 0 | 0 | pending |
| 2026-W48 (27 Nov) | Dexerto / Today / Daily Dot / SFGATE / NBC / Fox / CBS via domain search (B) | 6 | 0 | 0 | pending |
| 2026-W48 (27 Nov) | Mothership / Korea Herald / Korea Times / J-CAST / Yahoo JP via domain search (B) | 8 | 0 | 0 | pending |
| 2026-W48 (27 Nov) | English / Japanese / Korean / German pattern searches | 5 | 0 | 0 | pending |
| 2026-W48 (27 Nov) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | pending |
| 2026-W49 (3 Dec) | Dexerto / Inc / Fox / NBC / CP24 via search (B) | 6 | 0 | 0 | pending |
| 2026-W49 (3 Dec) | Mothership / Korea Herald / Korea Times / SCMP / Sixth Tone / Global Times via domain search (B) | 1 | 0 | 0 | pending |
| 2026-W49 (3 Dec) | China.com / 163 / HK01 / Sing Tao / Maeil / Nate (ZH/KO pattern + outlet) (B) | 8 | 0 | 0 | pending |
| 2026-W49 (3 Dec) | Japanese pattern searches (HASHOUT, Chunichi, J-CAST) | 3 | 1 | 0 | pending |
| 2026-W49 (3 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | pending |
| 2026-W50 (9 Dec) | Dexerto / US local TV / Mothership / SCMP / Asiae via domain search (B) | 5 (all known or old) | 0 | 0 | pending |
| 2026-W50 (9 Dec) | Korean pattern + outlets (Sports Kyunghyang, iMBC, Ilgan, MT, supple, Insight) (B) | 2 | 1 | 0 | pending |
| 2026-W50 (9 Dec) | Chinese-language pattern searches (163, ctdsb, LTN/UDN) (B) | 3 | 0 | 0 | pending |
| 2026-W50 (9 Dec) | Japanese pattern + outlets (J-CAST, HASHOUT, coki) (B) | 2 | 0 | 0 | pending |
| 2026-W50 (9 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | pending |
| 2026-W50 (10 Dec) | The Paper / ifeng / 163 / BJNews / Ming Pao (ZH outlet + pattern) (B) | 3 | 1 | 1 | pending |
| 2026-W50 (10 Dec) | Dexerto / Mothership / Daily Dot / Today / NBC via domain search (B) | 6 | 0 | 0 | pending |
| 2026-W50 (10 Dec) | J-CAST / Yahoo JP / HASHOUT (JA pattern + outlets) (B) | 4 | 0 | 0 | pending |
| 2026-W50 (10 Dec) | Korean pattern + outlets (WowTV, Nate, Asiae) (B) | 3 | 0 | 0 | pending |
| 2026-W50 (10 Dec) | LTN / UDN / ETtoday / HK01 (ZH traditional) (B) | 3 | 0 | 0 | pending |
| 2026-W50 (10 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | pending |
| 2026-W50 (11 Dec) | English AI-backlash pattern searches → Retail Times / LBC / Dexerto / Sussex Express (B) | 4 | 2 | 0 | pending |
| 2026-W50 (11 Dec) | Dexerto / Daily Dot / SFGATE / Today / NBC / CBS via domain search (B) | 3 | 0 | 0 | pending |
| 2026-W50 (11 Dec) | Korea Herald / Korea Times / Asiae + Korean pattern (B) | 2 | 0 | 0 | pending |
| 2026-W50 (11 Dec) | ETtoday / UDN / LTN (ZH traditional) (B) | 2 | 0 | 0 | pending |
| 2026-W50 (11 Dec) | Mothership / SCMP / Sixth Tone / Chinese outlets / J-CAST / SoraNews24 (B) | 1 | 0 | 0 | pending |
| 2026-W50 (11 Dec) | Channel A: platform-filtered search + feeds (feeds refused) | 1 | 0 | 0 | pending |
| 2026-W50 (12 Dec) | Korean pattern searches → Money Today / Korea JoongAng Daily / Asiae / Herald (B) | 2 | 2 | 1 | pending |
| 2026-W50 (12 Dec) | Dexerto / Daily Dot / SFGATE / Today / NBC / CBS / Inc. via domain search (B) | 2 | 0 | 0 | pending |
| 2026-W50 (12 Dec) | Mothership / SCMP / ABC AU (B) | 3 | 0 | 0 | pending |
| 2026-W50 (12 Dec) | Chinese / Japanese / Taiwanese pattern + outlet searches (B) | 7 | 0 | 0 | pending |
| 2026-W50 (12 Dec) | Channel A: platform-filtered search + feeds (feeds hung) | 1 | 0 | 0 | pending |
| 2026-W50 (13 Dec) | Dexerto / Daily Dot / SFGATE / Today / NBC / CBS / Fox Business via domain search (B) | 4 | 1 | 0 | pending |
| 2026-W50 (13 Dec) | ETtoday / SETN / TVBS / HK01 (ZH traditional) (B) | 3 | 0 | 0 | pending |
| 2026-W50 (13 Dec) | Korean pattern + Insight/Wikitree/Korea Times (B) | 2 | 0 | 0 | pending |
| 2026-W50 (13 Dec) | Mothership / SCMP / Sixth Tone / Stuff / NZ Herald (B) | 3 | 0 | 0 | pending |
| 2026-W50 (13 Dec) | Japanese pattern + J-CAST / Yahoo Japan (B) | 2 | 0 | 0 | pending |
| 2026-W50 (13 Dec) | Chinese pattern + Sina/163 (B) | 1 | 0 | 0 | pending |
| 2026-W50 (13 Dec) | Channel A: platform-filtered search (feeds unreachable) | 1 | 0 | 0 | pending |
| 2026-W51 (14 Dec) | Chinese-traditional pattern searches → ETtoday / UDN / EBC / FTV / 4gTV (B) | 2 | 1 | 0 | pending |
| 2026-W51 (14 Dec) | Japanese pattern → yutura / J-CAST / Yahoo JP (B) | 2 | 1 | 0 | pending |
| 2026-W51 (14 Dec) | Chinese pattern → HK01 / HKET / QQ (B) | 2 | 0 | 0 | pending |
| 2026-W51 (14 Dec) | Korean pattern → Nate / Wikitree / WowTV (B) | 3 (all known) | 0 | 0 | pending |
| 2026-W51 (14 Dec) | Dexerto / Daily Dot / SFGATE / Today / NBC / CBS / Fox Business via domain search (B) | 2 | 0 | 0 | pending |
| 2026-W51 (14 Dec) | Mothership / SCMP / Global Times / Sixth Tone via domain search (B) | 0 | 0 | 0 | pending |
| 2026-W51 (14 Dec) | English pattern searches → Malay Mail / blogTO / SmartCompany / LBC (B) | 5 | 0 | 0 | pending |
| 2026-W51 (14 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
| 2026-W51 (15 Dec) | Dexerto / Daily Dot / SFGATE / Today via domain search (B) | 1 | 1 | 0 | pending |
| 2026-W51 (15 Dec) | WikiTree / Asiae / MT / Nate via domain search (B) | 5 | 0 | 0 | pending |
| 2026-W51 (15 Dec) | Chinese pattern searches → 10jqka / Sina / The Paper (B) | 1 | 0 | 0 | pending |
| 2026-W51 (15 Dec) | ETtoday / UDN / LTN / TVBS via domain search (B) | 1 | 0 | 0 | pending |
| 2026-W51 (15 Dec) | Japanese pattern / J-CAST (B) | 3 | 0 | 0 | pending |
| 2026-W51 (15 Dec) | English pattern searches (B) | 3 | 0 | 0 | pending |
| 2026-W51 (15 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
| 2026-W51 (16 Dec) | Mothership via domain search (B) | 5 | 1 | 0 | pending |
| 2026-W51 (16 Dec) | WikiTree / Nate / Asiae (B) | 4 | 0 | 0 | pending |
| 2026-W51 (16 Dec) | J-CAST / coki (Japanese pattern) (B) | 3 | 0 | 0 | pending |
| 2026-W51 (16 Dec) | The Paper / china.com (Chinese pattern) (B) | 2 | 0 | 0 | pending |
| 2026-W51 (16 Dec) | Dexerto / Today / SFGATE / NBC via domain search (B) | 1 | 0 | 0 | pending |
| 2026-W51 (16 Dec) | English pattern searches (B) | 5 | 0 | 0 | pending |
| 2026-W51 (16 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
| 2026-W51 (17 Dec) | Today / CBS / SFGATE / Dexerto via domain search (B) | 4 | 1 | 0 | pending |
| 2026-W51 (17 Dec) | The Paper / Sina / ifeng / ctdsb (Chinese pattern) (B) | 4 | 1 | 0 | pending |
| 2026-W51 (17 Dec) | J-CAST (B) | 3 | 0 | 0 | pending |
| 2026-W51 (17 Dec) | WikiTree / Nate (B) | 2 | 0 | 0 | pending |
| 2026-W51 (17 Dec) | Mothership / Malay Mail / AsiaOne / HK01 (B) | 1 | 0 | 0 | pending |
| 2026-W51 (17 Dec) | English pattern searches (B) | 3 | 0 | 0 | pending |
| 2026-W51 (17 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
| 2026-W51 (18 Dec) | Mothership (B) | 2 | 0 | 0 | |
| 2026-W51 (18 Dec) | Dexerto / Inc. / Today / NBC / SFGATE via search (B) | 4 | 0 | 0 | |
| 2026-W51 (18 Dec) | SCMP (B) | 2 | 0 | 0 | |
| 2026-W51 (18 Dec) | J-CAST / hashout / DIME (B) | 2 | 0 | 0 | |
| 2026-W51 (18 Dec) | udn / ETtoday / World Journal (B) | 1 | 0 | 0 | |
| 2026-W51 (18 Dec) | WikiTree / Korean pattern (B) | 1 | 0 | 0 | |
| 2026-W51 (18 Dec) | English pattern searches (B) | 6 | 0 | 0 | |
| 2026-W51 (18 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
| 2026-W51 (19 Dec) | Mothership (B) | 2 | 1 (B-2) | 0 | |
| 2026-W51 (19 Dec) | Today / Dexerto / SFGATE / CBS local (B) | 4 | 1 (B-1) | 0 | |
| 2026-W51 (19 Dec) | ETtoday / udn / LTN / TVBS (B) | 4 | 0 | 0 | |
| 2026-W51 (19 Dec) | J-CAST / Yahoo Japan (B) | 3 | 0 | 0 | |
| 2026-W51 (19 Dec) | Chinese pattern (163 / ifeng) (B) | 1 | 0 | 0 | |
| 2026-W51 (19 Dec) | Korean pattern (Nate / Newsis) (B) | 4 | 0 | 0 | |
| 2026-W51 (19 Dec) | English pattern searches (B) | 5 | 0 | 0 | |
| 2026-W51 (19 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
| 2026-W52 (23 Dec) | ETtoday / udn / LTN / SETN / HK01 / TVBS / Chinatimes (B) | 1 | 1 (B-1) | 0 | |
| 2026-W52 (23 Dec) | Chinese pattern (GMW / Sina / 163) (B) | 4 | 1 (B-2) | 0 | |
| 2026-W52 (23 Dec) | Mothership (B) | 2 | 0 | 0 | |
| 2026-W52 (23 Dec) | Dexerto / Today / Daily Dot / CBS / Inc. (B) | 4 | 0 | 0 | |
| 2026-W52 (23 Dec) | J-CAST / hashout / Yahoo Japan / jprime (B) | 4 | 0 | 0 | |
| 2026-W52 (23 Dec) | Korean pattern (Khan / Daum / Insight / JoongAng) (B) | 4 | 0 | 0 | |
| 2026-W52 (23 Dec) | English pattern searches (B) | 4 | 0 | 0 | |
| 2026-W52 (23 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
| 2026-W52 (24 Dec) | ETtoday / udn / SETN / Mirror Media / NOWnews / Chinatimes / HK01 (B) | 5 | 1 (B-1, pick) | 1 | |
| 2026-W52 (24 Dec) | Dexerto / Today / Daily Dot / Mothership / AsiaOne / Independent SG (B) | 8 | 0 | 0 | |
| 2026-W52 (24 Dec) | Chinese pattern (163 / Sina / ifeng / GMW) (B) | 3 | 0 | 0 | |
| 2026-W52 (24 Dec) | Japanese pattern (aggregators via search) (B) | 5 | 0 | 0 | |
| 2026-W52 (24 Dec) | Korean pattern (fnnews / Insight / Nate) (B) | 4 | 0 | 0 | |
| 2026-W52 (24 Dec) | English pattern searches (B) | 3 | 0 | 0 | |
| 2026-W52 (24 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
| 2026-W52 (25 Dec) | Korean pattern / outlets (fnnews / Wikitree / Kyeonggi / YTN) (B) | 3 | 1 (B-1, candidate) | 0 | |
| 2026-W52 (25 Dec) | Chinese pattern (Sina / GMW / ifeng / Red Star / HK01) (B) | 8 | 0 | 0 | |
| 2026-W52 (25 Dec) | Japanese pattern (J-CAST / hashout / Nlab) (B) | 1 | 0 | 0 | |
| 2026-W52 (25 Dec) | Mothership / Sing Tao / The Standard HK (B) | 5 | 0 | 0 | |
| 2026-W52 (25 Dec) | English pattern searches (FPJ / Yahoo / Khaosod / local US) (B) | 7 | 0 | 0 | |
| 2026-W52 (25 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
| 2026-W52 (26 Dec) | Chinese pattern searches → ifeng / GMW / Xinhua / 36Kr (B) | 8 | 1 | 0 | |
| 2026-W52 (26 Dec) | Japanese pattern (J-CAST / Hokkaido Shimbun / hashout) (B) | 3 | 0 | 0 | |
| 2026-W52 (26 Dec) | Mothership via domain search (B) | 7 | 0 | 0 | |
| 2026-W52 (26 Dec) | English pattern searches (Inc / Dexerto / Fast Company / local US) (B) | 8 | 0 | 0 | |
| 2026-W52 (26 Dec) | Korean / Taiwanese pattern searches (B) | 2 | 0 | 0 | |
| 2026-W52 (26 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
| 2026-W52 (27 Dec) | Chinese pattern searches (36Kr / Weibo / GMW / Hangzhou Net) (B) | 6 | 0 | 0 | |
| 2026-W52 (27 Dec) | The Standard HK via domain search (B) | 3 | 0 | 0 | (1 handed to Report A) |
| 2026-W52 (27 Dec) | Mothership / Sixth Tone / SCMP via domain search (B) | 7 | 0 | 0 | |
| 2026-W52 (27 Dec) | Korean / Japanese / Taiwanese pattern searches (B) | 8 | 0 | 0 | |
| 2026-W52 (27 Dec) | English pattern + outlet searches (Dexerto / Daily Dot / local US) (B) | 5 | 0 | 0 | |
| 2026-W52 (27 Dec) | Channel A: feeds unreachable; x.com / weibo.com search (A) | 1 (footage only) | 0 | 0 | |
| 2026-W53 (28 Dec) | Mothership via domain search (B) | 7 | 0 | 0 | |
| 2026-W53 (28 Dec) | The Standard / HK01 / Sing Tao (B) | 2 | 0 | 0 | |
| 2026-W53 (28 Dec) | Taiwanese outlets (ETtoday / udn / Mirror Media / NOWnews) (B) | 2 | 0 | 0 | |
| 2026-W53 (28 Dec) | Korean pattern / outlets (Wikitree / imaeil / fnnews / Insight) (B) | 3 | 0 | 0 | |
| 2026-W53 (28 Dec) | Chinese pattern (The Paper / 163 / Sina / 36Kr) (B) | 7 | 0 | 0 | |
| 2026-W53 (28 Dec) | Japanese pattern (J-CAST / DIME / aggregators) (B) | 3 | 0 | 0 | |
| 2026-W53 (28 Dec) | English pattern + outlet searches (Dexerto / Daily Dot / Distractify / local US / UK / AU) (B) | 8 | 0 | 0 | |
| 2026-W53 (28 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
| 2026-W53 (29 Dec) | Taiwanese outlets (ETtoday / udn / Storm / China Times / CTWANT) (B) | 4 | 0 | 0 | |
| 2026-W53 (29 Dec) | HK01 / Jiemian / The Paper (B) | 3 | 0 | 0 | |
| 2026-W53 (29 Dec) | Mothership via domain search (B) | 3 | 0 | 0 | |
| 2026-W53 (29 Dec) | Japanese (J-CAST / livedoor) (B) | 1 | 0 | 0 | |
| 2026-W53 (29 Dec) | Korean pattern (Fnnews / Wikitree) (B) | 2 | 0 | 0 | |
| 2026-W53 (29 Dec) | Chinese pattern (jrj / 36Kr / Sina / ifeng) (B) | 4 | 0 | 0 | |
| 2026-W53 (29 Dec) | English pattern (AI backlash → ABC / Mediaweek; UK / US local) (B) | 3 | 1 | 0 | |
| 2026-W53 (29 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
| 2026-W53 (30 Dec) | Chinese pattern (The Paper / gmw / HK01 / ifeng) (B) | 4 | 1 | 0 | |
| 2026-W53 (30 Dec) | English pattern (review lawsuit → Law Commentary / CoastTV) (B) | 4 | 1 | 0 | |
| 2026-W53 (30 Dec) | Taiwanese outlets (ETtoday / TVBS / CTWANT) (B) | 5 | 1 | 0 | |
| 2026-W53 (30 Dec) | Japanese pattern (J-CAST / blogs) (B) | 3 | 0 | 0 | |
| 2026-W53 (30 Dec) | Korean (Asiae / Nate) (B) | 3 | 0 | 0 | |
| 2026-W53 (30 Dec) | Mothership (B) | 3 | 0 | 0 | |
| 2026-W53 (30 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
| 2026-W53 (31 Dec) | Korean pattern (News1 / Newsis / Wikitree / Nate) (B) | 3 | 1 | 0 | |
| 2026-W53 (31 Dec) | Mothership (B) | 5 | 0 | 0 | |
| 2026-W53 (31 Dec) | Dexerto (B) | 1 | 0 | 0 | |
| 2026-W53 (31 Dec) | Japanese pattern (ねとらぼ / Hokkaido Shimbun / J-CAST) (B) | 4 | 0 | 0 | |
| 2026-W53 (31 Dec) | Chinese pattern (36Kr / yzwb / gmw) (B) | 4 | 0 | 0 | |
| 2026-W53 (31 Dec) | English pattern (Yahoo / Fast Company / WBTV / Retail Gazette) (B) | 5 | 0 | 0 | |
| 2026-W53 (31 Dec) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
| 2026-W53 (1 Jan) | Mothership (B) | 3 | 0 | 0 | |
| 2026-W53 (1 Jan) | VnExpress International (B) | 1 | 1 | 0 | |
| 2026-W53 (1 Jan) | Chinese outlets (极目 / The Paper / yzwb / TVBS) (B) | 5 | 0 | 0 | |
| 2026-W53 (1 Jan) | Japanese (J-CAST) (B) | 4 | 0 | 0 | |
| 2026-W53 (1 Jan) | Korean pattern (Newsis / News1) (B) | 2 | 0 | 0 | |
| 2026-W53 (1 Jan) | English pattern (Dexerto / Inc / Daily Dot / Patch / KCUR) (B) | 7 | 0 | 0 | |
| 2026-W53 (1 Jan) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
| 2027-W53 (2 Jan) | German/Austrian pattern (derStandard / SN / echo24) (B) | 2 | 1 | 0 | |
| 2027-W53 (2 Jan) | Taiwan outlets (ETtoday / LTN / SETN / Mirror) (B) | 2 | 1 | 0 | |
| 2027-W53 (2 Jan) | HK outlets (HK01 / Sing Tao) (B) | 2 | 0 | 0 | |
| 2027-W53 (2 Jan) | Japanese pattern (Hokkaido Shimbun / J-CAST / hashout) (B) | 4 | 0 | 0 | |
| 2027-W53 (2 Jan) | Chinese pattern (gmw / chinaventure) (B) | 3 | 0 | 0 | |
| 2027-W53 (2 Jan) | Korean pattern (Wikitree / Nocut) (B) | 2 | 0 | 0 | |
| 2027-W53 (2 Jan) | English pattern (Dexerto / Nerd Stash / Fast Company / Bored Panda / Mothership) (B) | 7 | 0 | 0 | |
| 2027-W53 (2 Jan) | Channel A feeds (Reddit/Trends RSS) | 0 (unreachable) | 0 | 0 | |
