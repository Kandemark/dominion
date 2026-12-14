# Dominion

A grand strategy game written entirely in [Swa](https://github.com/lugha-swa/swa), the Swahili systems programming language. The game is one statically linked x86-64 binary built by the Swa compiler alone; it talks to the Linux kernel and the Wayland compositor directly.

![The map, with a nation's card pinned and its dossier open](docs/picha/ramani.png)

You govern one of 232 nations on a hand-built world, starting in any year from 1700 to 2000. Every nation has its own constitution and its own people, and you can serve in any office: head of state, a minister, a member of the legislature, a provincial governor, or a village chief.

## What is in the game

- **A world of 232 nations:** six continents, 1,261 provinces and about 64,000 settlements, with rivers, roads, railways, ports and disputed territories.
- **A constitution for every nation:** twenty forms of government, from parliamentary republics and absolute monarchies to theocracies, juntas, tribal confederations and stateless communes. Zero to four legislative chambers, each with its own seating, size and way of choosing members. Parties across 22 ideologies.
- **A government you can work inside:** a tree of 17 to 108 offices built from the constitution. Appoint and dismiss where the constitution gives you the power; appointments that need confirmation go to a vote in the right chamber. Your personal assistant arranges meetings, superiors can accept, delay or refuse, and officials ask to see you.
- **Every seat is a person:** each chamber's members and the high court's justices are generated with a name, party, two traits, age, attitude to you, party loyalty, venality and influence. The Government page lists every house of power; open the Senate and talk to any senator.
- **Politics on hard mode:** you spend political capital (and treasury) to lobby members, pay them, have your assistant summon officials, whip your party, or ask a member to table a motion: impeach the Speaker (two thirds), no confidence, finance bills, inquiries, amnesty. Every member votes by party line, loyalty, attitude and payments, and each motion shows its forecast and odds. Bills that pass can be vetoed where your office has the power, and overridden by two thirds. The opposition tables its own motions when the government is weak, and payments can surface as scandals.
- **People who talk back:** with an AI provider switched on, every official answers in character (name, party, temperament, attitude to you) and the Adviser weighs what you intend. Each exchange carries measured consequences for the person's attitude and the nation's stability, legitimacy and treasury, and is remembered.
- **Decisions the engine owns:** when a conversation concludes something (a trade deal, a loan, sanctions, a tax change, a crackdown), the AI only emits one short line of parameters. The engine reads it, clamps every number, records it in the save's decision ledger and applies it week by week until it expires. A small local model is enough.
- **Time:** one turn is one week from 1 January of the start year. Continue advances one week, one month, three months, or until the next event that needs you. A calendar of cabinet meetings, sittings, press briefings and your own appointments, and an inbox of requests and warnings every week.
- **The World page:** a press feed generated from the simulation (economies growing or shrinking, a new largest economy, unrest, your own agreements) where every report can be answered through the Adviser, plus rankings with sparklines, movers, forms of government, ruling blocs and an instability watch.
- **A currency for every nation:** eight great powers on the gold standard, other currencies pegged to a power (with reserves that can run out and break the peg) or floating. Every page shows a nation's figures in its own currency, so a billion in one nation is not a billion in another.
- **Markets and money:** every nation has a stock exchange of 4 to 40 listed companies from the industries of the start year, an index, and the industrialists and oligarchs who own them. The Economy page is a market terminal: command line, ticker tape, equity monitor, order ticket, sectors, movers, rich list, every world currency, cross rates, a gold desk, and a region / nation / world scope. Meet any tycoon in person. Every company has its own page: a candle, bar, line or area chart over 1 month to a year with volume and the sector and index laid over it, week-by-week open/high/low/close with what moved the price (market, sector, the company itself), owners, sector peers worldwide, news, your position with dividends received, and an order ticket. Prices keep three years of history; every week has five trading days, so charts show daily candles up to six months and weekly candles for one and three years, with 20- and 50-period moving averages, Bollinger bands and an RSI or MACD pane. A Risk & Return tab measures daily returns over 12 months or 3 years: volatility, Sharpe and Sortino ratios, beta, alpha, correlation, drawdown, value at risk, expected shortfall, skewness and kurtosis, with the return distribution, the company against the market, rolling volatility and drawdown charted. Every table sorts by clicking its headings. Companies live and die: each has revenue, margins, cash and debt; a share register of investors, the state, funds and the player that changes as they buy and sell; a chief executive, finance and technology chiefs and a chair who retire, are sacked, are hired away, fall in scandals or are replaced by new owners. Companies are founded in growing sectors, are rescued, merge, are taken private or go bankrupt, and every event appears on the company's history and the market wire. Alongside listed companies there are private firms and state enterprises that are not listed: private firms list on the main, alternative or growth market as they grow, states nationalise or privatise according to who governs, and owners take companies private. Every company has a profile (what it does, where it is based, how many people work for it) and Kilele-style key data: open, high, low, previous close, volume, turnover, shares, free float, EPS, DPS, revenue, margin, cash, debt.
- **Faces from the peoples of the world:** every official, member, magnate and adviser has a portrait drawn from the peoples of their nation (generated from the world: skin, hair, eyes, features and build vary by region, with minorities from neighbours), aged to their real age and dressed for their office and era. Your own face can only take looks found in your nation.
- **Decisions that cannot wait:** meeting requests and the week's diary must be answered (meet or decline, attend or skip) before time moves on.
- **Your own person:** a Profile terminal with four tabs. DOSSIER shows political capital, scandal risk, legitimacy, net worth and standing as cards, your file (office, party, traits, ideology, who you answer to, whom you appoint, aide, heir, salary, record), every official as a dot by branch and attitude, your closest allies and fiercest rivals, your wealth, personal advisers and network. WEALTH, CIRCLE (a sortable table of every official; click to meet) and RECORD (weekly charts) go deeper. Weekly history is saved with the game.
- **A generated constitution:** every nation's constitution is produced by rules from its own institutions: every office, ministry, chamber, committee and province, the rights its form of government and era admit, the division of powers, the courts, finance, elections, emergency and amendment. It is laid out as a paginated book of parts, articles and numbered clauses, and its numbers (vote thresholds, delays, veto and override, terms) drive the politics engine. Amend any parameter or repeal any clause by that constitution's own procedure; other nations amend theirs, so constitutions evolve.
- **Nations that live:** every nation moves every week on its own: stability, legitimacy and treasury follow its economy, and strikes, protests, coups, elections, devaluations and market sell-offs happen and reach the news.
- **47 simulation systems:** economy, population, politics, military, diplomacy, culture, technology and more. Every number on screen comes from them, and each nation starts with a year of economic history.
- **Research without a ceiling:** every nation researches twelve fields, each an open-ended index that rises with research spending, its share of the budget, wealth, culture and spillover from neighbours ahead, and falls through upkeep decay, war and scholars leaving in unrest. There is no list of inventions and no end: levels act smoothly on the treasury, legitimacy, stability, the economy, population growth and military equipment, measured against the world average. Spending above 2.2% of output costs the treasury.
- **Living cultures:** every nation has peoples, languages and faiths whose shares move every week: minorities assimilate (slower where the constitution protects language and minorities), languages shift faster than identities, migrants arrive from poorer neighbours, faith follows theocracies and influential neighbours while wealth and learning grow the unaffiliated. The people hold their own outlook on five axes, drifting toward the government and toward more influential neighbours; a wide gap wears down legitimacy and unprotected minorities raise tension. Cultural influence has no ceiling and can fall. Peoples, languages and faiths are named per world; none is ranked better.

| | |
|---|---|
| ![Overview dashboard](docs/picha/muhtasari.png) | ![World ranking](docs/picha/dunia.png) |
| **Overview:** the nation at a glance | **World:** press, rankings, forms of government, instability |
| ![Politics terminal](docs/picha/siasa.png) | ![Government](docs/picha/serikali.png) |
| **Politics:** a government terminal: chambers, parties, cabinet, motions, wire | **Government:** houses of power, every office holder with a face |
| ![Military terminal](docs/picha/jeshi.png) | ![Diplomacy terminal](docs/picha/diplomasia.png) |
| **Military:** forces, order of battle, balance of forces | **Diplomacy:** nearest nations, disputes, agreements |
| ![Economy](docs/picha/uchumi.png) | ![Calendar](docs/picha/kalenda.png) |
| **Economy:** the market terminal | **Calendar:** the state's diary, week by week |
| ![Constitution](docs/picha/katiba.png) | ![Inbox](docs/picha/kikasha.png) |
| **Constitution:** a map of power you can rewire, checks on power, rights, the text | **Inbox:** requests, diary, warnings |
| ![Culture](docs/picha/utamaduni.png) | ![Technology](docs/picha/teknolojia.png) |
| **Culture:** peoples, languages, faiths, outlook against government, influence | **Technology:** twelve open-ended fields, budget shares, spillover, effects |
| ![Profile](docs/picha/wasifu.png) | ![Portraits](docs/picha/nyuso.png) |
| **Profile:** your file, standing among officials, wealth, advisers, network | **Portraits:** officials of six nations, north to south, drawn from each nation's peoples |
| ![Company page](docs/picha/kampuni.png) | ![Equity monitor](docs/picha/hisa.png) |
| **Company page:** candles with volume, sector and index, owners, peers, what moved it | **Equity monitor:** every listed company, sortable by any column |
| ![Owners and leaders](docs/picha/kampuni_wamiliki.png) | ![All companies](docs/picha/makampuni_yote.png) |
| **Owners and leaders:** share register, executives, the company's history | **All companies:** listed, private and state enterprises, sortable |
| ![Nation page](docs/picha/taifa.png) | |
| **Nation page:** any nation, with diplomacy it can accept or refuse | |
| ![Risk and return](docs/picha/hatari.png) | ![Chart indicators](docs/picha/chati_viashiria.png) |
| **Risk and return:** volatility, beta, drawdown, return spread, against the index | **Indicators:** moving averages, Bollinger bands, RSI and MACD |

## Requirements

- Linux on x86-64
- A Wayland compositor (developed on Hyprland)
- The Swa compiler from [lugha-swa/swa](https://github.com/lugha-swa/swa), main branch with [lugha-swa/swa#407](https://github.com/lugha-swa/swa/pull/407) (the game needs more than 1,024 top-level variables)

## Build and run

```bash
cd swa
swa --programu moduli/programu/dominion.swa > dominion
chmod +x dominion
./dominion
```

Run it from the `swa/` directory: the game reads `rasilimali/` (world and fonts) and writes `saves/` relative to it. It opens full screen; F11 switches to a window.

| Option | Effect |
|---|---|
| `--dirishani` | start in a window instead of full screen |
| `--mwaka Y` | start year, 1700 to 2000 (default 1900) |
| `--skrini S` | start on page S |
| `--bila-dirisha W H` | render off-screen at W×H without opening a window (with `--fremu N --dampo file` for captures) |
| `--kipimo-ui P` | interface size in percent (100 to 200) instead of the automatic one |
| `--kielekezi X Y` | off-screen: put the pointer at screen pixel (X, Y) after any clicks, so hover states show |
| `--matunzio` | open the component gallery: every shared component and design token at the current interface size |

## Playing

- **Side navigation** opens each page: Map, Profile, Overview, Inbox, Calendar, World, Politics, Government, Constitution, Military, Diplomacy, Economy, Culture, Technology, Settings. Esc returns to the map. The arrows at the top left, a two-finger swipe on a touchpad, or the mouse's side buttons go back and forward through the pages you opened. Clicking any nation (rankings, neighbours, disputes, agreements, the map drawer, your own nation's name at the top) opens its page: figures, relations with you, neighbours, largest companies, links to its own screens, and diplomacy. Proposals (trade, non-aggression, alliance, loans, peace) go to their government, which accepts or refuses by its view of you, its politics, its treasury and any disputed border; envoys, aid, sanctions and war are yours alone, and war asks for confirmation.
- **Economy terminal:** the function keys switch between MARKETS, EQUITIES, FX, PEOPLE and MACRO; SCOPE switches between REGION, NATION and WORLD. Click a security to open its page and trade from the order ticket; click any table heading to sort by it (click again to reverse); click a name in the rich list for their profile and *MEET* them.
- **Constitution terminal (CNST):** CHARTER is a map of power drawn from the clauses in force: the people, the regions, each chamber, the head of state, the head of government, the courts and the cabinet, joined by what each does to the other (elects, appoints, confirms, confidence, veto, reviews, removes). Drag from a dot to an office to give it a new power, or select an office and change how it is chosen, its seats, term, veto or the majority it needs; every change goes into one draft, new lines show in gold, and *Propose as amendment* sends the whole draft as a single amendment (one cost in political capital, one vote) with the forecast beside it. Nothing selected shows the checks on power as plain facts. TEXT is the paginated document (scroll with the wheel; select a clause, step a value and *Propose*); RIGHTS lists all 36 rights with limits, courts and emergency status; AMENDMENTS shows the procedure, pending and past amendments and the world's constitution versions. Click any line to open its article.
- **Map:** drag to pan, wheel to zoom. Hover over a nation for its card; click to pin the card and open the nation's dossier. The cards along the bottom open their pages.
- **Paper cases:** every paper a ministry raises has its own case page (*Open the case* on the Desk, in the Inbox and on the Cabinet's Programmes board). A stepper follows it from Raised to Checked: looked into, drafted, waiting for you, in the chamber, law, and the review that compares the measure it set out to change against today. Draft history is a tree: the party most against the paper sets its price as a branch, the ministry drafts from it, and every redraft you ask for (a chip such as *Phase it* or *Exempt the eastern provinces*, or words typed in the box; a number becomes the new amount) starts a new branch and costs political capital, while going back to any earlier draft is free. What happened lists each step week by week with the evidence it used. Details give the expected vote and how the parties take it; who has to agree shows the minister, the treasury, the head of government and the largest coalition partner, and signing over their objections costs standing. Papers that need a law go to the chamber as a government bill and become law when the vote passes; the rest start when you sign.
- **Meetings:** *Schedule meeting* in the Inbox, or *Pick a time* on a request in the decisions panel, opens the scheduler: pick a day on the month grid (free days are bright), a free hour (busy hours show what fills them), 30 minutes, 1 hour or 2 hours, the place (your study, their office, the cabinet room, dinner, off the record) and up to two others who come along. Standing and political capital change before you confirm, and making them wait costs standing every week. The agenda both sides read goes into the meeting itself.
- **Continue** (top right) or **Space** advances time. The arrow on the button chooses how far: one week, one month, three months, or until the next event (a request, a warning, or a meeting in your diary; at most six months).
- **World page:** *Respond* on any report puts a question to the Adviser on the Government page; *Open nation* shows that nation. Rankings sort by GDP, growth, stability or population.
- **Government page:** choose a house of power on the left (Executive, each chamber, Judiciary, Armed forces, Regions, Parties, Your office), then a person in the middle. Their dossier on the right holds every action: *Talk*, *Request meeting*, *Assistant: summon*, *Lobby*, *Table a motion*, payments of 5M, 20M or 50M, *Dismiss and replace*, *Take this office*. Motions and bills show the forecast vote and odds; *Veto* appears when a bill awaits your assent. Type to speak, Enter to send.
- **Settings:** interface language (English, Kiswahili, Français), the AI adviser, and under Appearance the interface size. Automatic keeps the layout the size it has at 1080 lines on any screen (131% at 2560×1440); text, edges, faces and the map stay drawn at the screen's full resolution.

### AI adviser

Choose in Settings:

- **Off:** the game makes no network connections.
- **Local model on this computer:** Ollama at `127.0.0.1:11434`.
- **Custom server with API key:** any chat-completions server reachable over plain HTTP.

The address, model and key live in `swa/saves/akili`, created with owner-only permissions:

```
mtoa=2
anwani=127.0.0.1
bandari=11434
modeli=llama3
ufunguo=your-key
tokeni=400
```

`mtoa` is 0 (off), 1 (local) or 2 (custom). The address must be a numeric IPv4 address. Hosted providers that only accept HTTPS need a local gateway that speaks plain HTTP.

## Tests

Every `jaribio_*.swa` under `swa/moduli` is a self-checking test program:

```bash
cd swa
for f in $(find moduli -name 'jaribio_*.swa' | grep -v wayland/jaribio_dirisha); do
  swa --programu "$f" > /tmp/t && chmod +x /tmp/t && /tmp/t /tmp/t.out > /dev/null || echo "FAILED $f"
done
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md): how the code is organised, the frame loop, the world file, rendering, localisation and the AI protocol
- [Naming rules](swa/KANUNI-MAJINA.md) (in Swahili): module prefixes for every part of the code
- [Contributing](CONTRIBUTING.md)

## What is not Swa yet

- `swa/rasilimali/dunia.bin`, the world, was produced from the approved map with external tooling. The generator is being ported to Swa; its random-number core already is (`moduli/dunia/nasibu_mt.swa`).
- The fonts in `swa/rasilimali/fonti` are Noto, under the SIL Open Font License. Swa parses and rasterises them itself.

## License

GNU Affero General Public License v3.0. See [LICENSE](LICENSE).
