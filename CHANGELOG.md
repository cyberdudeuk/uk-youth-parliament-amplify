# Release log

Generated from `data/changelog.json` by `tools/make_docs.py`. The portal shows the same log on its Release log screen, and flags each new (NEW) or changed (UPD) screen in the drawer and on the screen itself.

## 1.0.0 · 2026-11-23 · Not yet released

**Version 1.0.0.** Planned for UK Parliament Week 2026. Amplify opened to the public as a release candidate instead; the owner decides when it becomes 1.0.0.

## 1.0.0-rc.12 · 2026-12-31 · Release candidate

**Content brought up to date for the new year.** The votes at 16 Bill, the under-16 social media rules, the latest NEET figures and the final report on young people and work are all up to date, and nothing that has finished is shown as still to come.

- **NEW** `latest`: Four updates: votes at 16 finishes Lords committee stage, the social media age rules, 959,000 young people NEET, and the final Milburn report.
- **CHANGED** `launch`: UK Parliament Week 2026 is over, so this screen now says what happened, what is next and which activities work all year (D50).
- **CHANGED** `numbers`: NEET figures now cover July to September 2026, from the ONS release of 26 November.
- **CHANGED** `civic`: The votes at 16 Bill's stage and the May 2027 elections are rechecked, including that votes at 16 will not be in place for the Northern Ireland elections.
- **CHANGED** `care`: The planned start of the under-16 social media rules is now a date: 26 May 2027, if Parliament approves them.

## 1.0.0-rc.11 · 2026-12-24 · Release candidate

**Helplines re-checked, and a crisis line for Northern Ireland.** Every helpline was checked again before the holidays. Lifeline is added for Northern Ireland, where NHS 111 does not run, and Meic now shows its number and hours.

- **NEW** `sources`: Lifeline: Northern Ireland's free 24-hour crisis line, 0808 808 8000 (D49).
- **CHANGED** `sources`: NHS 111 now says it covers England, Scotland and Wales, and to choose the mental health option. Childline, Meic and YoungMinds have current contact details and hours.
- **CHANGED** `golive`: Readiness re-checked. The weekly upkeep gate is now Partial, because the task has opened no pull request since 29 November.

## 1.0.0-rc.10 · 2026-11-20 · Release candidate

**Compiled at build time, and a totals counter built switched off.** The page no longer ships an in-browser compiler and formats dates and numbers with cached formatters, so it shows its title sooner on low-end phones. A cookie-free totals counter is built, with its data protection impact assessment, and stays off until the owner signs that off.

- **CHANGED** `home`: Faster on low-end phones: the 3.1 MB in-browser compiler, which was never used, is no longer shipped, and dates and numbers are formatted once. On a phone-class CPU the title appears in about 1.97 s, down from 2.25 s (O16, D48).
- **NEW** `health`: Screens opened, totals only: a panel for the cookie-free counter's daily totals with a read-with-care note. It says the counter is off until it is switched on (O18, REQ-37).
- **NEW** `incl`: A Totals counter switch in Access and language settings. Browsers that send Global Privacy Control or Do Not Track are never counted.
- **CHANGED** `about`: The privacy wording follows the counter's real state, so it stays true whether the counter is on or off.

## 1.0.0-rc.9 · 2026-11-17 · Release candidate

**One front door, and the participation gaps filled.** Home now leads with its title and a Who are you? chooser instead of a closed petition's splash and a stack of banners. Every way to take part gains elections and parties, laws in each nation, councils and rights, and organising, reporting and building.

- **CHANGED** `home`: Who are you? opens three places to start and a tour for each of eight audiences. On a phone the page title moved up from 1,227px to about 480px (D44).
- **CHANGED** `hub`: The petition story splash no longer opens by itself; watch it from Campaign hub or the masthead (D44).
- **CHANGED** `home`: This screen becomes About this screen: one line, closed until you open it, holding the audience picker, the content class and what changed (D44).
- **NEW** `civic`: Elections and parties, Laws in each nation, Councils and rights, and Organise, report, build: dates and deadlines, parties explained neutrally, Holyrood, Senedd and Stormont stages, council questions and petitions, the four children's commissioners, civic tech, youth journalism, students' unions and careers in Parliament.
- **NEW** `numbers`: Who is on the electoral register, by age.
- **CHANGED** `incl`: The access features card opens Access settings, and Easy Read can be switched on from Inclusion & reach.
- **FIXED** `civic`: Gaps once marked Built in this release now say On Amplify, which stays true after the next release (D45).
- **FIXED** `hub`: A replayed petition story no longer closes itself while you read it (D46).

## 1.0.0-rc.8 · 2026-11-17 · Release candidate

**See the data, read it easily, learn by doing.** Issue domains now show how much each issue matters: what young people voted for, worry about and have actually done, in six views. A new screen sets out young people in the UK in official numbers. Academy lessons are real and interactive, Easy Read summaries cover every screen, and cards that named an issue now open it.

- **NEW** `issues`: How much it matters: a wheel of Make Your Mark 2024 votes, shares against 2022, worry beside votes, what young people did, ten years of turnout and a table. Each domain says which ballot topic covers it.
- **NEW** `numbers`: Young people in numbers: who they are, stage of life, money and home, where they live, what they face, hopes and voice, and opportunity gaps, with every chart available as a table.
- **FIXED** `acad`: The four modules open real, sourced lessons with a question each. Progress starts empty and stays on your device; the fake complete and locked states are gone (D40).
- **NEW** `home`: Easy Read: switch it on in Access and language settings to see a short Easy Read summary at the top of every screen (D41).
- **CHANGED** `policy`: Manifesto cards open their issue domain. A relaunch no source supports and a stale "three days ago" are corrected (D42, D43).
- **FIXED** `track`: The petition entry no longer says a relaunch is planned; none has been announced (D42).

## 1.0.0-rc.7 · 2026-11-17 · Release candidate

**Measure without tracking.** The graphics pack is also published as a GitHub release file so its total downloads can be counted with no tracking on the portal, and the contact form now tells anyone worried about their safety where to go instead.

- **CHANGED** `campaign`: Download the graphics pack from GitHub, where downloads are counted in total only, or from this site as before (D38).
- **CHANGED** `about`: About now says what Amplify counts instead of analytics, and that nothing tracks visitors.
- **FIXED** `care`: The contact form opens with where to go if you are worried about your safety: a trusted adult, Childline on 0800 1111, or 999 (D39).

## 1.0.0-rc.6 · 2026-11-17 · Release candidate

**Every way to take part.** A new Foundations screen on young people's political and civic participation, by age and nation, every fact sourced, with a register of participation gaps; eight new glossary terms.

- **NEW** `civic`: Every way to take part: what opens up at each age, filterable by nation; registering and voting by nation, voter ID and why registration matters.
- **NEW** `civic`: Stand and serve (candidacy, trustee, governor, jury), Influence (MPs, peers, committee evidence at Westminster, the Senedd and Stormont, consultations, citizens' assemblies, participatory budgeting) and How laws are made.
- **NEW** `civic`: Civic life: volunteering ages, the DofE, protest rights by nation with safeguarding, and UNCRC Article 12; a Gaps register filterable by domain and status.
- **NEW** `graph`: Glossary and knowledge graph: Attainer, Voter Authority Certificate, Age of participation, Royal Assent, Citizens' assembly, Participatory budgeting, Appropriate adult and Charity trustee added.

## 1.0.0-rc.5 · 2026-11-17 · Release candidate

**Inside Parliament.** A new Foundations screen on how Parliament actually runs, in six tabs, with every fact sourced and dated, and eight new glossary terms.

- **NEW** `parliament`: Inside Parliament: the parliamentary year, a chart of both Houses' sitting hours, a Commons sitting day in order and how to read the Order Paper.
- **NEW** `parliament`: A day in the life: a Member of Youth Parliament, a backbench MP and a peer side by side, pointing to the UK Youth Parliament's own guides rather than repeating them.
- **NEW** `parliament`: Who does what, filterable by House: Speaker, Leaders of both Houses, whips, Lord Speaker, Crossbench Convenor, Procedure Committee and clerks, each linking to who holds the role now.
- **NEW** `parliament`: The building from the 1834 fire to Restoration and Renewal; who changes the rules; how to use it in a campaign; and related campaigns, themes and topics, filterable by where they live.
- **NEW** `graph`: Glossary and knowledge graph: Order Paper, State Opening, Business statement, Whip, Crossbench peer, Procedure Committee, Westminster Hall debate and Adjournment debate added.

## 1.0.0-rc.4 · 2026-11-16 · Release candidate

**Weekly upkeep: helplines re-checked, two new updates.** Helplines re-verified against each service's own website on 16 November 2026; no closures or number changes. Two dated, sourced updates added to What's new, and two new glossary terms.

- **UPD** `care`: Safeguarding & support: Childline, Samaritans, Shout, The Mix and YoungMinds re-verified on their own websites (16 Nov 2026), no number changes; Childline is now marked verified; the Samaritans Welsh Language Line shows its hours, every day 7pm to 11pm.
- **NEW** `latest`: What's new: the Votes at 16 Bill reached Lords committee stage on 2 November 2026; MPs debated the review of young people and work on 3 November 2026.
- **NEW** `graph`: Glossary and knowledge graph: NEET and Committee stage added.

## 1.0.0-rc.3 · 2026-11-16 · Release candidate

**Campaign kit redesign for UK Parliament Week.** The campaign collateral redesigned from a scan of award-winning youth campaigns, inside the Brand & style rules, with a downloadable graphics pack (defects D30 to D34).

- **UPD** `campaign`: Campaign kit: new-look posters, social card and ambassador badge, drawn from what worked in Give an X, Bite Back, This Girl Can, #LikeAGirl and She Can STEM, using only Amplify's shapes and hues. Three new pieces: a Government Digital and Data careers poster, a poster to fill in for UK Parliament Week groups, and a sticker sheet. Fonts are now embedded so posters print as designed (D30, D31). New graphics pack: one zip with every graphic, images sized for Teams, Viva Engage, email, LinkedIn, Instagram, Stories and TikTok, and a six-slide carousel (D32). New films: a 35-second film and three 15-second vertical shorts for TikTok, Reels, Shorts and Stories, silent with on-screen captions and a transcript each, never playing by themselves. Links to Amplify now show the campaign card when shared (D34).

## 1.0.0-rc.2 · 2026-11-15 · Release candidate

**Safeguarding and honesty fixes before launch.** Four launch blockers fixed (defects D25 to D28), and the readiness record brought up to date.

- **UPD** `research`: Research & design: signing up to take part is paused until Amplify has a named safeguarding lead and procedure (gate G06), and the screen says why in plain words. Withdrawing a research contribution stays available through the contact form (D25).
- **UPD** `ambassadors`: Ambassadors & champions: sign-ups are paused, and the sign-up form is taken down, until safeguarding is in place; the screen says why (D25).
- **UPD** `pledge`: Pledge: the name box is optional and says it is saved only on this device; a new 'Clear my pledges from this device' button removes them; the phone view no longer claims public sharing, a pledge wall, messaging or a message on the day, and the unsourced relaunch sentence is gone (D26, D27).
- **UPD** `trust`: Safeguards & audiences: the privacy promise to parents now matches what the pledge form does (D27).
- **UPD** `golive`: Go-live readiness: G19 closed (pull request 5 merged 15 Nov 2026, 09:26 UTC); G20 closed (owner confirmed 15 Nov 2026 that Amplify is a personal project, so employer agreement does not apply); new Must gate G24, owner sign-off by 22 November; G06 stays open and lists what is paused (D28).

## 1.0.0-rc.1 · 2026-11-15 · Release candidate

**Sources, safeguards, self-checks and help.** Everything below is new or changed since the first published build earlier today.

- **NEW** `home`: Home: a landing page after the splash that explains what Amplify is, who it is for and how to use it, with tours and quick routes. A rolling hero carousel with spotlights, which pauses on hover, focus or the pause button and stops under reduced motion.
- **NEW** `sources`: Trusted sources: official and voluntary-sector sources, filterable by theme, nation and audience, each checked and dated, with a pan-UK coverage grid.
- **NEW** `latest`: What's new: dated changes since the design, from the April 2027 wage rates to the under-16 social media ban.
- **NEW** `trust`: Safeguards & audiences: who the portal is for, including parents and carers, the frameworks it follows, and how it reaches every voice. Includes a d/Deaf participation checklist and every UK official and sign language, with what is supported and what is open. Adds age-related access: which routes a young person can use themselves at each age, and how an adult can act on their behalf.
- **NEW** `health`: Portal health: the portal checks its own freshness and shows its checks, defects and open items.
- **NEW** `changes`: This release log.
- **NEW** `help`: Help & adoption: a user manual, adoption guides for each audience and step-by-step tutorials.
- **NEW** `feedback`: Have your say: an idea and feature box, bug and issue reporting, and how suggestions are handled. Under 13s are told an adult can post for them, as GitHub accounts start at 13.
- **NEW** `launch`: UK Parliament Week launch: the plan and activities for launching Amplify during UKPW 2026. Add UK Parliament Week to Google or Outlook calendars, and share it to Teams, Google Classroom or WhatsApp, for adults and allies.
- **NEW** `about`: About Amplify: who is behind it, why it exists, its mission, aims, goals, objectives and the outcomes it is working towards.
- **UPD** `guide`: Three new guided tours: new here, parents and carers, and the UK Parliament Week launch. Tours now show a step bar on every screen they visit.
- **UPD** `care`: Helplines re-checked: HOPELINE247 removed (closed 7 September 2026), The Mix now by text, NHS 111 added, Samaritans' Welsh line added.
- **UPD** `map`: Local routes map: a land outline replaces street tiles that no longer load.
- **UPD** `hub`: Illustrations replace the empty image boxes, and a launch countdown for UK Parliament Week.
- **UPD** `corner`: Cornerstone illustrations drawn from the brand's six shapes.
- **NEW** `media`: Media centre: approved descriptions with copy buttons, key facts with sources, illustrations and the rules for using them.
- **NEW** `communities`: Communities, networks and youth groups hub, by kind of group, for every UK nation.
- **NEW** `involve`: Contribute: ways to help build, check and look after the portal by time and skill, the roles you could take on, how a change gets in, and the rules that keep contributors safe.
- **NEW** `research`: Research & design: join the research panel, or help with UI, UX, graphic and content design. It sets out a safeguarding promise for young people and families, research questions and rounds, You said we did, working groups, badges and a usability score worked out on your device. It also lists, by MoSCoW, what was ported from DQ Commons, the GitHub repos asset catalogue and govukOS. A research bundle is generated in docs/research/.
- **NEW** `service`: Personas & journeys: eight proto-personas, including a d/Deaf or disabled young person, with needs, pain points and safety; 18 user stories, each with the checks that prove it; six journeys; five service blueprints; and five workflows, from build and release to a safeguarding concern. The same content, with flowcharts, is generated in docs/service-design/.
- **NEW** `ambassadors`: Ambassadors and champions: supporter, champion and ambassador levels, a safeguarding promise and code of conduct, and a no-personal-details form to register interest. A pilot until the owner confirms it (O12).
- **NEW** `campaign`: Campaign kit: two printable posters, a social card and an ambassador badge drawn in code, posts to adapt, a five-minute assembly and dates to plan around.
- **NEW** `learn`: Training and sessions: eight ready-to-run sessions, from Democracy in 20 minutes to DevOps in an afternoon, each with outcomes, steps and the screens to use.
- **NEW** `stem`: STEM spotlight: a shout-out for girls and young women in coding, engineering, architecture and DevOps, with sourced facts, free opportunities and a DevOps path built on this portal's own pipeline.
- **UPD** `sources`: Trusted sources: a new STEM, coding and engineering theme with twelve sourced organisations and programmes, including TechFirst, which took over CyberFirst on 1 September 2026.
- **UPD** `home`: Tooltips everywhere: every drawer item and header control explains itself on hover or keyboard focus, and an explainer bar on each screen can be tailored to who you are: young person, parent or carer, youth worker, teacher, club leader or ally.
- **NEW** `golive`: Go-live readiness: the gates for the public launch by area and MoSCoW, each with its status, the checks that prove it and who must act, plus the self-routines that keep the portal right once it is live. Since then: the owner's publishing decision is recorded (public on GitHub Pages since 15 November 2026), the public address opens this portal rather than the original design, and posters and sharing point to it.
- **UPD** `home`: Splash (Signal and Manifesto): no longer links a different charity inside the UK Youth Parliament's name, no longer states votes at 16 as law while the Bill is in the Lords, and credits the typed line as Amplify's own words. It is now a labelled dialog: Escape enters, Tab stays inside, and it never closes by itself once you interact. It names the launch dates, and the constituency dots reflow on phones and tablets. Toolkit messages no longer state votes at 16 as law either.
- **UPD** `campaign`: Campaign kit and Media centre: artwork opens in an in-page viewer with Print (only the artwork prints), Save and a copy on GitHub, because the host blocks opening files in a new tab. The drawer now scrolls on its own on every screen.
- **UPD** `stem`: STEM & tech: now covers science, innovation, data and AI, digital, cyber, engineering and enterprise architecture (its business, data, application, technology and security layers, each with its government role). It adds a section on careers in government and the public sector, with apprenticeships, internships and graduate schemes across all four nations, and links tech to youth voice. 16 new sourced organisations and schemes.
- **NEW** `product`: Product, roadmap & backlog: vision, mission, strategy, product specification, update schedule, roadmap (now, next, later) and a requirements backlog, each requirement traced to the screens that deliver it and the checks that prove it, plus how it is all tracked on GitHub and the new words in this release.
- **NEW** `notify`: Alerts & notifications: launch countdown, updated since your last visit, safety notices, dates coming up and upkeep notices, each dismissible, with choices kept in this browser only; plus an Atom news feed and GitHub watching, with no email list and no tracking.
- **UPD** `graph`: Glossary & graph: the new terms from this release (safeguarding, Online Safety Act, open source, CI, DevOps, user-centred design, enterprise architecture, apprenticeships, AI literacy, roadmap and more), each with other names, links in the graph and a matching tooltip. Also published as a SKOS vocabulary (glossary-skos.json).
- **UPD** `home`: Every screen: a Share button (your device's share menu, or copy the link and share to Teams, Classroom or WhatsApp), the alerts that apply, and a news ticker chosen for that screen, which pauses on hover, on focus and with its own button, and stands still if you prefer reduced motion.

## 0.1.0 · 2026-11-15 · Published

**First published build.** The Claude Design project turned into a page that can be sent: portal view first, unofficial-prototype notices, the footer and colophon, and fonts and scripts served by the portal itself.
