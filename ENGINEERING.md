# Engineering records

[Profile](https://github.com/zfen0061-lang) · [Interactive examples](https://zfen0061-lang.github.io/engineering/) · [中文项目笔记](https://github.com/zfen0061-lang/zfen0061-lang/blob/main/CASES.zh-CN.md)

## Orca · Sorting negative amounts in Hebrew exports

**[Merged PR #102187](https://github.com/stablyai/orca/pull/102187)** · TypeScript · 2027-01-01 UTC · [My commit on Orca’s main branch](https://github.com/stablyai/orca/commit/be0e7834eea35c123987e58877b8daea7c50689a)

In [Orca #102175](https://github.com/stablyai/orca/issues/102175), two cells that look like `-5` and `-25` contain an invisible direction mark before the minus sign. `Intl.NumberFormat('he-IL')` adds it to keep the sign on the correct side of the digits. Orca fell back to a text comparison, which put −5 first in ascending order.

| Before · −5 precedes −25 | Change · −25 precedes −5 |
| --- | --- |
| <img src="art/orca-rtl-before.png" width="425" alt="Ascending order starts with items A then C"> | <img src="art/orca-rtl-after.png" width="425" alt="Ascending order starts with items C then A"> |

My first change recognized direction marks near the sign and currency symbol. A mark between digits still prevents them from being read as one number.

I checked both sort directions in Orca’s `CsvViewer` with four synthetic rows. Every cell kept its original text, including the marks. Across 86 comparisons with six locale settings and mixed inputs, the number of sorting errors fell from 58 to zero.

[Automated review](https://github.com/stablyai/orca/pull/102187#discussion_r5118434765) caught two more cases. A run of marks could leave one behind, and removing one could expose a leading space before a number. [Neil confirmed](https://github.com/stablyai/orca/pull/102187#discussion_r5118474894) that my follow-up fixed both cases. All 16 inspection tests and 20 additional comparisons passed, including a 60,000-character run between digits.

Neil [extended the fix](https://github.com/stablyai/orca/commit/793f0cf69f5c1395f5cfc4b1ef429de72dc4c7b3) to cover prefix symbols and currency codes. I checked his version against 1,472 pairs of marked and unmarked inputs. Each pair sorted the same way. This comparison checks consistency, including inputs whose punctuation is ambiguous.

## Orca · Reading iteration dates in French

**[Merged PR #102118](https://github.com/stablyai/orca/pull/102118)** · TypeScript · 1 Jan 2027 UTC · [My commit on Orca’s main branch](https://github.com/stablyai/orca/commit/9adda14a2f9001db3cae7b38c34c66afe0a0be72)

A seven-day iteration starting on 3 April appeared as `4/3 – 4/9` in the French interface. [Orca #102116](https://github.com/stablyai/orca/issues/102116) shows how that range can be read as March to September. Both the table and roadmap use the same header.

| Original French display | With French date order |
| --- | --- |
| <img src="art/orca-iteration-before.png" width="425" alt="French table and roadmap show 4/3 to 4/9 and 12/29 to 1/4"> | <img src="art/orca-iteration-after.png" width="425" alt="French headers display 03/04 to 09/04 and 29/12 to 04/01"> |

I switched one mounted header in each layout from English to French and back in Chromium, using synthetic project data. The English labels stayed the same and the French labels changed immediately. The browser stayed in English on Los Angeles time.

GitHub iteration dates represent calendar days. The patch formats both ends in UTC using Orca’s display language. A separate function check matched the expected local date order for 12 locale settings, six date ranges and four system time zones, including a leap day and a year boundary.

## Orca · Preserving links in Linear descriptions

**[Merged PR #102099](https://github.com/stablyai/orca/pull/102099)** · TypeScript · 1 Jan 2027 UTC · [My commit on Orca’s main branch](https://github.com/stablyai/orca/commit/54bd00bac2d67437a6c9a8128f5be2fad8acf60e)

A description can contain a link to `app/users/[id]/page.tsx` and a separate reference to a guide called `[id]`. In [Orca #102094](https://github.com/stablyai/orca/issues/102094), typing one word at the beginning changed the destination of the first link. Nothing in its visible label warned the author.

| Original code, saved and reopened | After the fix, saved and reopened |
| --- | --- |
| <img src="art/orca-linear-before.png" width="425" alt="Page points to app/users/[id](/guide/ids)/page.tsx"> | <img src="art/orca-linear-after.png" width="425" alt="Page keeps the route app/users/[id]/page.tsx and the separate id link opens the guide"> |

I mounted Orca’s Linear description editor with synthetic text in Chromium, typed `Updated `, moved focus away and reopened the Markdown returned by `onSave`. The comparison shows the actual link targets and saved text. The fixture used no live Linear workspace.

The regression test caught two different failures. The original code rewrote the path, and the first patch missed a reference after an unmatched `](`. The [revision](https://github.com/stablyai/orca/pull/102099#discussion_r5118276040) reuses the parser’s paragraph and table cell boundaries. All 169 tests in seven related suites passed. The [maintainer](https://github.com/stablyai/orca/pull/102099#discussion_r5118322631) accepted a remaining edge case involving a linked image and unmatched backticks.

## Orca · Sorting a Danish price list

**[Merged PR #102036](https://github.com/stablyai/orca/pull/102036)** · TypeScript · 1 Jan 2027 UTC · [My commit on Orca’s main branch](https://github.com/stablyai/orca/commit/6e949022a476edb212372deed2ff0514e56023b8)

In [Orca #102030](https://github.com/stablyai/orca/issues/102030), the price column is marked **ascending**, yet 1,250.50 kroner appears before 75. The period in the Danish currency symbol `kr.` makes the viewer treat the column as text. Recognizing the full symbol lets the existing number parser compare the values.

| Before · A, B, C | After · B, C, A |
| --- | --- |
| <img src="art/orca-dkk-before.png" width="425" alt="Price ascending places 1.250,50 kr. before 75,00 kr."> | <img src="art/orca-dkk-after.png" width="425" alt="Price ascending shows 75,00 kr., 900,00 kr., then 1.250,50 kr."> |

I generated three synthetic prices with `Intl.NumberFormat('da-DK', { style: 'currency', currency: 'DKK' })` and used Chromium to sort them in Orca’s `CsvViewer` fixture. Both directions preserved the item and price pairs. The new regression case failed on the original code, then all 13 tests in the inspection suite passed.

During [review](https://github.com/stablyai/orca/pull/102036#discussion_r5118047829), I checked the currency symbols against the Unicode locale data for [Danish](https://github.com/unicode-org/cldr/blob/10396d06bab94d47ec94e06c95cc5d8f7d38ec24/common/main/da.xml#L6307-L6313) and [Swedish](https://github.com/unicode-org/cldr/blob/10396d06bab94d47ec94e06c95cc5d8f7d38ec24/common/main/sv.xml#L8303-L8309). The distinction matters. Treating `kr.` and `kr` as the same currency could sort mixed amounts as if they shared a unit.

## Orca · Recovering from a failed folder import

[Original report #101525](https://github.com/stablyai/orca/issues/101525) · [Open PR #102193](https://github.com/stablyai/orca/pull/102193) · TypeScript

In [Orca #101525](https://github.com/stablyai/orca/issues/101525), the picker returns `web`, `broken`, `api` and `docs`. Orca opens `web` and stops at `broken`. The [existing warning](https://github.com/stablyai/orca/pull/101527) leaves the user guessing which other folders need to be added again.

| Before · generic warning | Change · names and selection positions |
| --- | --- |
| <img src="art/orca-folders-before.png" width="425" alt="The warning below the four example folders says some were skipped"> | <img src="art/orca-folders-after.png" width="425" alt="The warning names number 3, api, and number 4, docs"> |

The notice lists up to three untried folder names. Their original positions distinguish folders with the same name without exposing their parent paths. The batch still stops at the first failure.

[Review](https://github.com/stablyai/orca/pull/102193#discussion_r5118489252) caught an extra count when an earlier folder had already been scanned for individual confirmation. I reproduced the error and limited the count to the untried tail.

I compared 21 simulated batches, including 50,000 folders and an offline WSL filter. In Chromium, I used the real batch handler and notification component with simulated picker and folder results. Ten original scenarios and two review cases passed. I checked the English and Chinese layouts.

## [Optimus UI · Merged PR #2664](https://github.com/openng-org/optimus-ui/pull/2664) &nbsp; / &nbsp; Angular · 31 Dec 2026

A date picker could slide off either side of a 414 px screen in a right-to-left layout. The [first review](https://github.com/openng-org/optimus-ui/pull/2664#issuecomment-8198686397) caught a second problem. Repositioning a partially scaled panel during its opening animation could leave a 5.25 px gap even in left-to-right mode.

The [revision](https://github.com/zfen0061-lang/optimus-ui/commit/66fe3a5f3756de350631508da831bbba6837c8dc) uses the layout width and chooses the starting edge from the text direction. All 154 focused tests passed. The full run passed 7,706 tests and skipped 90, including the focused suite in those totals. Separate Chromium and WebKit checks covered both directions. Firefox verification remains incomplete.

[Commit on main](https://github.com/openng-org/optimus-ui/commit/f9484e689f3ed4ca510b26b9b1c9ea82f6761d2d) · [Maintainer approval](https://github.com/openng-org/optimus-ui/pull/2664#pullrequestreview-6565902495) · [Completed issue](https://github.com/openng-org/optimus-ui/issues/2662)

After the merge, [MeAkib ported the fix and its tests to `next`](https://github.com/openng-org/optimus-ui/pull/2698). The DatePicker test now calls `overlay()` to read the signal on that branch.

## [M3E · Merged PR #222](https://github.com/matraic/m3e/pull/222) &nbsp; / &nbsp; TypeScript · Accessibility

Keyboard users could reach the footer of a long dialog but had no way to scroll the message. The fix adds a tab stop when text overflows and the message has no other tabbable elements. Both new scenarios failed on the original build. **All 42 Chromium dialog scenarios passed** with the fix, including Tab and PageDown. [M3E v2.18.0](https://github.com/matraic/m3e/releases/tag/v2.18.0) shipped the fix and listed `@zfen0061-lang` under **New Contributors**.

[User report](https://github.com/matraic/m3e/issues/219) · [Commit on main](https://github.com/matraic/m3e/commit/57753340d6376dea0452f96e9f01eb8eba4c79c9) · [Maintainer feedback](https://github.com/matraic/m3e/pull/222#issuecomment-8195826935) · [Contributors](https://github.com/matraic/m3e/graphs/contributors)

## [PaperMindAI · Merged PR #44](https://github.com/sat-06/PaperMindAI/pull/44) &nbsp; / &nbsp; Python · ONNX · FAISS · 31 Dec 2026

The original offline retrieval benchmark covered eight questions over nine synthetic pages. The first result was relevant for every query, yet one comparison needed a second page ranked fourth. That left **Recall@3 at 93.75%** even with MRR@3 of 1.00. A community member reproduced the results on Linux.

After [the maintainer asked about citation coverage](https://github.com/sat-06/PaperMindAI/issues/21#issuecomment-8196835778), I [reworked the fixture and the metrics](https://github.com/zfen0061-lang/PaperMindAI/commit/ef35b958407bd22dd5e82a73c5f2047b8380079c). Each expected page maps to its first source number, or to a missing value. Moving from three to six results raised complete evidence from 7/8 to 8/8 questions. Mean evidence precision fell from 37.50% to 20.83%. Claim support still needs a separate review of the answer.

[Original benchmark](https://github.com/zfen0061-lang/PaperMindAI/blob/2dbd751b37e167a39de5e97c4f4468ed47fdc320/backend/scripts/benchmark_retrieval.py) · [Questions and labels](https://github.com/zfen0061-lang/PaperMindAI/blob/2dbd751b37e167a39de5e97c4f4468ed47fdc320/backend/scripts/retrieval_cases.json) · [Linux reproduction](https://github.com/sat-06/PaperMindAI/issues/21#issuecomment-8189896328)

[Commit on main](https://github.com/sat-06/PaperMindAI/commit/c9d4dc9f7403b0d05ecdf005d3caf8820756097c) · [Maintainer approval](https://github.com/sat-06/PaperMindAI/pull/44#pullrequestreview-6570940210) · [Completed issue](https://github.com/sat-06/PaperMindAI/issues/21)

## [Apache ECharts · PR #22125](https://github.com/apache/echarts/pull/22125) &nbsp; / &nbsp; TypeScript

A chart updated from 10 to 20 while its open data view still showed 10. I submitted a fix that refreshes the existing editor and preserves unsaved edits. Three of the five new tests failed on the original code. **All five passed with the patch.**

[User report](https://github.com/apache/echarts/issues/12594) · [Implementation](https://github.com/zfen0061-lang/echarts/blob/e3f858e966e711b2250d1781b664445aa2c333e4/src/component/toolbox/feature/DataView.ts) · [Regression tests](https://github.com/zfen0061-lang/echarts/blob/e3f858e966e711b2250d1781b664445aa2c333e4/test/ut/spec/component/toolbox/dataView.test.ts)

## Orca · Windows terminal menu

[Issue #75777](https://github.com/stablyai/orca/issues/75777) describes two ways of opening a terminal that disagree. With a custom Windows executable saved, Ctrl+T selects it. The **+** menu offers PowerShell first, and searching for the saved shell finds nothing.

| Before | After |
| --- | --- |
| <img src="art/orca-shell-before.png" width="360" alt="The first option in the new-tab menu is PowerShell."> | <img src="art/orca-shell-after.png" width="360" alt="The first option is my-shell, with PowerShell and CMD still available."> |

I used a synthetic workspace and the path `C:\Program Files\Portable Shell\my-shell.exe` in the project's tab bar fixture. The patched menu shows only the executable name. Both a click and a search for `my-shell` use the same default action as Ctrl+T. A Chromium fixture verified the selection through the shell resolver.

In a separate [Windows launch test](https://github.com/stablyai/orca/pull/98997), the saved path pointed to `pwsh.exe`. On the original code, the default action opened PowerShell 7, the first menu entry opened Windows PowerShell 5, and search found no match. With the patch, **all three paths launched PowerShell 7**. The explicit CMD entry still launched CMD.

Both runs of the isolated ConPTY test completed seven launches with exit code 0. The test exercised the callbacks and shell resolver outside the full Electron app.

[PR #98997](https://github.com/stablyai/orca/pull/98997) covers [the menu issue](https://github.com/stablyai/orca/issues/102066). I checked the menu label against the resolved executable in eleven synthetic folder and host configurations. Four disagreed on the first patch. All eleven agreed after the follow-up. This check stopped at shell resolution.

## Orca · Finding a skill across languages

[PR #102061](https://github.com/stablyai/orca/pull/102061) · [Review follow-up](https://github.com/stablyai/orca/pull/102061#discussion_r5118135483)

The [maintainer kept the existing search behavior](https://github.com/stablyai/orca/pull/102061#issuecomment-8288226909). The team would reconsider if someone encountered this in a real list. These examples use synthetic data, and the patch was closed without a merge.

In my test, a bot listed a skill with the description “İstanbul team review”, yet a search for `istanbul` returned an empty list. [Issue #102056](https://github.com/stablyai/orca/issues/102056) traces the mismatch to a separate filter in Bots settings. The proposed patch reused Orca’s text search helpers to fix the match while keeping the original spelling on screen.

| Before | After |
| --- | --- |
| <img src="art/orca-skills-before.png" width="400" alt="Searching for istanbul shows no matching skills."> | <img src="art/orca-skills-after.png" width="400" alt="The same search finds pr-review with İstanbul in its description."> |

A ten-skill Chromium fixture exposed five missed searches including Turkish text, composed and decomposed accents, Hangul and a curly apostrophe. I also checked that pressing Escape clears the filter, the collapsed list still shows five skills, and a phrase cannot match across two separate fields.

CodeRabbit flagged a case where two combining marks change how the letter I is stored. Searching for one spelling originally found just one of three equivalent descriptions. The revised filter found all three and kept the existing match for `cafe` in decomposed `Café`.

OpenAI Codex assisted with the code and tests for these contributions. [View merged pull requests](https://github.com/search?q=is%3Apr+author%3Azfen0061-lang+is%3Apublic+-user%3Azfen0061-lang+is%3Amerged&type=pullrequests)

## Application verification

**[Certificate Admin Console](https://github.com/zfen0061-lang/certificate-admin-console)** · FastAPI, React, SQLAlchemy Core

Four simultaneous requests, a retry and a replay after restart produced one certificate and one issuance audit entry. Two exports of 100,000 rows matched byte for byte. [Acceptance results](https://github.com/zfen0061-lang/certificate-admin-console/blob/main/ai/verification.md)

**[FitWise](https://github.com/zfen0061-lang/FitWise)** · TypeScript, Express, PostgreSQL

A multi-step assessment resumes after refresh and rejects conflicting edits with HTTP 409. The test suite covers API behavior and desktop and mobile browser flows. [Tests](https://github.com/zfen0061-lang/FitWise/tree/main/tests) · [Interface](https://github.com/zfen0061-lang/FitWise/blob/main/docs/home.png)

I also built [Ocean Conquest](https://github.com/zfen0061-lang/ocean-conquest/tree/main/src), a 200-level strategy game with shared simulation code for the browser and Douyin.
