# Awesome Malaysia MCP

A list of [MCP (Model Context Protocol)](https://modelcontextprotocol.io) servers for Malaysian data and services. They let AI assistants such as Claude, ChatGPT, Cursor and Gemini use official open data, prayer times, transit, laws, tax rules and the accounting software Malaysian businesses use. I keep it as a hobby.

I checked every entry by hand. Each one is a working MCP server or connector, gives Malaysian data or services, and has a README that explains what it does. Unless it says otherwise, these are community projects and are not connected to the agencies or companies whose data they use.

**Hosted** means there is a public address you can connect to without running anything yourself.

Last checked: 1 December 2026.

## Contents

- [Government open data](#government-open-data)
- [Finance and Bank Negara](#finance-and-bank-negara)
- [Transport](#transport)
- [Weather](#weather)
- [Health](#health)
- [Prayer times and Islamic calendar](#prayer-times-and-islamic-calendar)
- [Calendars and public holidays](#calendars-and-public-holidays)
- [Law, Parliament and elections](#law-parliament-and-elections)
- [Tax, e-invoice and payroll](#tax-e-invoice-and-payroll)
- [Accounting software](#accounting-software)
- [Payments](#payments)
- [Property, land and utilities](#property-land-and-utilities)
- [Directories](#directories)

## Government open data

- [hithereiamaliff/mcp-datagovmy](https://github.com/hithereiamaliff/mcp-datagovmy) - Datasets and dashboards from data.gov.my, DOSM statistics, weather, flood warnings and GTFS transit data. Hosted.
- [lightyoruichi/datagovmy-mcp](https://github.com/lightyoruichi/datagovmy-mcp) - OpenDOSM and the data.gov.my catalogue, with ready-made tools for GDP, CPI, trade, fuel prices and population. Runs with `npx`.
- [faridyusof727/datagovmy-mcp](https://github.com/faridyusof727/datagovmy-mcp) - Go server for data.gov.my datasets such as population statistics.
- [mfaizalzain/mygov-mcp](https://github.com/mfaizalzain/mygov-mcp) - data.gov.my connector packaged as plugins for Claude Code, Codex and Gemini, using only the Python standard library. A hosted version is in [mygov-mcp-worker](https://github.com/mfaizalzain/mygov-mcp-worker).
- [pipeworx-io/mcp-opendosm-my](https://github.com/pipeworx-io/mcp-opendosm-my) - Keyless access to the OpenDOSM data catalogue, part of the Pipeworx MCP gateway.
- [Syakizz04/kira-dosm](https://github.com/Syakizz04/kira-dosm) - Matches a question to the right official statistics series and attaches the caveats, such as breaks in a series and revisions.
- [sasateguh/vintaj](https://github.com/sasateguh/vintaj) - Keeps dated copies of Malaysian open data, so you can see what a figure was on a past date and which numbers were later revised. English and Bahasa Melayu.
- [r3dz4r/datapulse-my](https://github.com/r3dz4r/datapulse-my) - Tracks how fresh and reliable 448 official Malaysian datasets are, including 30 GTFS transit feeds.

## Finance and Bank Negara

- [meisin/bnm-mcp](https://github.com/meisin/bnm-mcp) - Bank Negara Malaysia Open API: exchange rates, base rates, the OPR, Kijang Emas gold prices and more.
- [pipeworx-io/mcp-bnm-my](https://github.com/pipeworx-io/mcp-bnm-my) - Keyless Bank Negara Malaysia Open API: exchange rates, OPR, base rates and Kijang Emas.
- [aliyaalias19/mcp-server-malaysia-data](https://github.com/aliyaalias19/mcp-server-malaysia-data) - Bank Negara and data.gov.my data over MCP, REST and as a LangGraph agent tool, including interbank rates and consumer alerts.
- [hongster/bnm-mcp](https://github.com/hongster/bnm-mcp) - Go server for part of the Bank Negara API: financial consumer alerts and exchange rates.
- [dzaffren/bnmopendata](https://github.com/dzaffren/bnmopendata) - Bank Negara statistics from data.bnm.gov.my, such as daily foreign exchange turnover.

## Transport

- [hithereiamaliff/mcp-malaysiatransit](https://github.com/hithereiamaliff/mcp-malaysiatransit) - Real-time bus and train information and journey planning across more than 10 Malaysian cities. Hosted.
- [DanishNasarudin/data-gov-my-gtfs-mcp](https://github.com/DanishNasarudin/data-gov-my-gtfs-mcp) - Official data.gov.my GTFS feeds: live vehicle positions and scheduled KTMB departures. Hosted.
- [ZhunHao/ktmb](https://github.com/ZhunHao/ktmb) - KTMB rail data as a TypeScript library, REST API and MCP server, with live vehicle positions.
- [philyeolabs/RapidKL_MCP](https://github.com/philyeolabs/RapidKL_MCP) - RapidKL fares, station search and journey planning.
- [razier/mcp_klbus](https://github.com/razier/mcp_klbus) - Live RapidKL bus positions from GTFS-Realtime, filtered by route.
- [hithereiamaliff/serpapi-malaysia-transit](https://github.com/hithereiamaliff/serpapi-malaysia-transit) - Short tutorial project that finds bus stops near a place with live arrival times, including an MCP tool.

## Weather

- [zhenkai-dev/weather-by-met](https://github.com/zhenkai-dev/weather-by-met) - Forecasts from MET Malaysia by location and day.
- [yting27/weather-my-mcp](https://github.com/yting27/weather-my-mcp) - Forecasts, weather warnings, flood water levels and earthquake reports from data.gov.my.

## Health

- [azuriru3/kkm-data-mcp](https://github.com/azuriru3/kkm-data-mcp) - Ministry of Health (KKM) open data: blood donations since 2006, organ donation pledges, a search of about 5,000 public health facilities with nearest-facility lookup, and hospital bed use.

## Prayer times and Islamic calendar

- [zubir2k/esolat-mcp](https://github.com/zubir2k/esolat-mcp) - Official JAKIM e-Solat prayer times, nearest masjid and surau, and Islamic calendar events. A Cloudflare Workers version is in [esolat-cfworker](https://github.com/zubir2k/esolat-cfworker).
- [amanasmuei/mcp-server-malaysia-prayer-time](https://github.com/amanasmuei/mcp-server-malaysia-prayer-time) - Prayer times by city, coordinates or JAKIM zone.
- [khrnchn/waktu-solat-mcp](https://github.com/khrnchn/waktu-solat-mcp) - Today's and monthly prayer times and the next prayer, by JAKIM zone code.
- [shahrulestar/hijri-calendar](https://github.com/shahrulestar/hijri-calendar) - Malaysian Hijri calendar from 1447H to 1450H, with key dates such as Awal Ramadan, Aidilfitri and Aidiladha. Hosted.

## Calendars and public holidays

- [Junhui20/malaysia-calendar-api](https://github.com/Junhui20/malaysia-calendar-api) - Public holidays by state, school calendar, exam schedules, business days and long weekends, from official sources.
- [bilauitmcuti/mcp](https://github.com/bilauitmcuti/mcp) - UiTM academic calendar and Malaysian public holidays. Hosted, with Google sign-in.

## Law, Parliament and elections

- [matematicsolutions/my-eli-mcp](https://github.com/matematicsolutions/my-eli-mcp) - Federal Acts from Laws of Malaysia Online (Attorney-General's Chambers), with a citation on every answer.
- [Shanahan-Suresh/tanya-dewan](https://github.com/Shanahan-Suresh/tanya-dewan) - Ask about Malaysian law and Dewan Rakyat Hansard in English or Malay, with the source of every answer.
- [IndoTender/malaysia-court-mcp](https://github.com/IndoTender/malaysia-court-mcp) - Court judgment search from the Federal Court down to the Magistrates' Court. Hosted service.
- [TheCompanyAtlas/malaysia-company-court-mcp](https://github.com/TheCompanyAtlas/malaysia-company-court-mcp) - Company search by name or SSM number, linked to related court cases. Hosted service.
- [azwanzuharimi/electiondata_mcp](https://github.com/azwanzuharimi/electiondata_mcp) - ElectionData.MY: seat histories, results, candidates, parties and voter demographics for every election since 1955.
- [wanadzhar913/electiondata-my-mcp](https://github.com/wanadzhar913/electiondata-my-mcp) - Query the ElectionData.MY data lake with DuckDB SQL, down to individual polling streams. No API key needed.

## Tax, e-invoice and payroll

- [techtemplemy/mcp-myinvois](https://github.com/techtemplemy/mcp-myinvois) - Prepare, validate and submit LHDN MyInvois e-invoices by talking to your AI assistant.
- [HengYpinn/myinvois-mcp-rag](https://github.com/HengYpinn/myinvois-mcp-rag) - Answers questions from the MyInvois SDK documentation.
- [jakzaizzat/cukaimax-agent](https://github.com/jakzaizzat/cukaimax-agent) - Malaysian individual income tax guidance for Form BE and Form B, with links to the official sources. Hosted.
- [davidyapcc/malaysia-payroll-mcp](https://github.com/davidyapcc/malaysia-payroll-mcp) - EPF, SOCSO, EIS, PCB and net pay for a monthly salary, citing the official rate table behind each number.

## Accounting software

- [centry-digital/bukku](https://github.com/centry-digital/bukku) - MCP server and CLI for the Bukku accounting platform, published on npm.
- [CryptoCarey/Bukku-mcp](https://github.com/CryptoCarey/Bukku-mcp) - Invoices, payments, contacts and journal entries from Bukku.
- [z9systems/autocount-mcp](https://github.com/z9systems/autocount-mcp) - Read-only access to AutoCount Cloud Accounting: customers, stock and invoices.
- [jjjeremylee/AutoCountMCP](https://github.com/jjjeremylee/AutoCountMCP) - Connects Claude to an AutoCount accounting database to search invoices, debtors, stock and ledger balances.
- [z9systems/sql-account-mcp](https://github.com/z9systems/sql-account-mcp) - Read-only access to SQL Account: customers, stock, invoices and payments.
- [laurentyew/sqlaccount-mcp](https://github.com/laurentyew/sqlaccount-mcp) - SQL Account with read and write access, connected with one URL and an OAuth login. Hosted.
- [Taokeh/taokeh-mcp](https://github.com/Taokeh/taokeh-mcp) - Client code and skills for the hosted Taokeh connector, covering accounting, e-invoice and payroll for small businesses.

## Payments

- [afu-it/mpg](https://github.com/afu-it/mpg) - Compares the fees of 81 Malaysian payment gateways across FPX, cards, e-wallets, DuitNow QR and BNPL. Hosted.
- [mrslbt/xendit-mcp](https://github.com/mrslbt/xendit-mcp) - Xendit payments API: invoices, payouts, balances and transactions. Covers Malaysia along with other Southeast Asian countries.

## Property, land and utilities

- [BumiAtlas/malaysia-land-zoning-mcp](https://github.com/BumiAtlas/malaysia-land-zoning-mcp) - JUPEM cadastral land lots and local plan zoning. Hosted, with Google sign-in.
- [kkukoo/propertyguru-mcp](https://github.com/kkukoo/propertyguru-mcp) - PropertyGuru Malaysia and Singapore listing search. Unofficial.
- [StaticVish/air-selangor-mcp](https://github.com/StaticVish/air-selangor-mcp) - Air Selangor bills and due dates for your own account, written in Rust.

## Directories

- [enonforetsam/pasar-api](https://github.com/enonforetsam/pasar-api) - Southeast Asia first API directory that AI agents can search through MCP.

## Contributing

Know an MCP server for Malaysian data or services that is missing? Please read the [contributing guide](CONTRIBUTING.md) and open a pull request.

## License

[CC0 1.0](LICENSE). To the extent possible under law, the contributors have waived all copyright to this list.
