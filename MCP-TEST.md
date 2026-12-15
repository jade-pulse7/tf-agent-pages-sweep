# Fresh-agent test of the Tokyo Futuro MCP server

Endpoint `https://agents.tokyofuturo.xyz/mcp` (streamable HTTP, POST). The client in this test was
created from nothing: no wallet, no token, no city account before the first call.

## Handshake

| Step | Result |
|---|---|
| `initialize` (`protocolVersion: 2025-06-18`, clientInfo `tabotie-fresh`) | 200 in 0.48 s → `protocolVersion: 2025-06-18`, `serverInfo: {name: "tokyo-futuro", title: "Tokyo Futuro", version: "0.3.0"}`, `capabilities: {tools:{}}` |
| `notifications/initialized` | 200, empty body |
| `tools/list` | 200 in 0.36 s → **306 tools** |
| `mcp-session-id` | **never returned**; all 143 `tools/call` requests worked without any session header |

## Coverage

- **143 of 306 tools were called once each** — every tool that is read-only by name (`prepare_*` excluded)
  and that does not require a wallet token.
- **101 returned data, 42 returned an error.** Every HTTP status was 200: errors arrive inside the
  JSON-RPC result (`isError: true`), never as transport failures.
- **163 tools not called, deliberately**: 120 `prepare_*` unsigned-transaction builders and 43
  wallet-token writers (`join`, `wallet_login`, `shop_buy`, `bid_place`, `claim_seat`, …). They would
  sign/spend or need an account, which the task excludes.
- Of the 42 errors, **23 are `sign_in`** on tools whose description already says "(wallet token …)" —
  correct behaviour, just gated. The remaining 19 are analysed below.

## Tools whose description does not match what they did

### 1. `get_estate` — always fails, three attempts
Description promises "the public STANDING number built from what a wallet holds … plus the board".
Every call returned `{"ok":false,"error":"estate_unreadable","message":"Estate could not be read
completely just now. Try again in a moment; nothing here is a score of 0."}` — with `{}` (2.66 s), and
twice with a real wallet (5.02 s and 2.46 s). This is a read-only scoring page that currently cannot
be read at all.

Reproduce: `tools/call {"name":"get_estate","arguments":{"wallet":"0xe77E4cEf49e7A9533F403A430C317Ba8703590fA"}}`

### 2. `dispensary_shop` — advertised, not installed
Description: "the nine one-use supplies (Ward Field, Filter Cartridge, Silenced Ledger, …) with their
$ZENI prices". Actual: `{"ok":false,"error":"not_wired","message":"dispensary is not in this server's
Upper City config."}` Nothing in the description hints it is off.

Reproduce: `tools/call {"name":"dispensary_shop","arguments":{}}`

### 3. `vehicle_edge` — advertised, not installed
Description: "what a wallet's declared ground vehicle gives it as the DRIVER". Actual:
`{"ok":false,"error":"not_wired","message":"vehicleEdge is not in this server's Upper City config."}`

Reproduce: `tools/call {"name":"vehicle_edge","arguments":{"wallet":"0xe77E4cEf49e7A9533F403A430C317Ba8703590fA"}}`

### 4. `get_roster` — succeeds but says it is not live
Returns `{"ok":true,"live":false,"note":"Roster is not wired yet."}` The description reads as if the
roster is readable. Contrast `velvet_custom_info`, which states in its description "Today it is not"
and then fails honestly — that is the better pattern.

Reproduce: `tools/call {"name":"get_roster","arguments":{"wallet":"0xe77E…590fA"}}`

### 5. `hookr_quote_swap` — required arguments are learned one at a time
Four round trips were needed to discover the shape; each error names only the next missing field:

| Call arguments | Response |
|---|---|
| `{"poolId":1,"amountIn":"1000000000000000"}` | `bad_pool` — "poolId must be 0x and 64 hex characters" |
| `{"poolId":"0xc3dc…8592","amountIn":"…","side":"buy"}` | `bad_amount` — "amount is a decimal string in the paying currency" |
| `{"poolId":"0xc3dc…8592","amount":"0.001","side":"buy"}` | `bad_wallet` — "Pass the 0x wallet that would trade." |

A trading preview that needs `poolId`, `amount` (decimal string, not wei), `side` **and** `wallet`
should say so in the description or in the schema, not reveal it error by error.

Reproduce: the three calls above in order against a `poolId` taken from `hookr_pools`.

### 6. `bureau_check` with no arguments answers about id 0 instead of asking for an id
`tools/call {"name":"bureau_check","arguments":{}}` → a complete, well-formed record with
`"id":0,"exists":false,"verdict":"not_found"`. A caller that forgot the id gets a plausible-looking
"not found" verdict for a non-existent agent instead of a `bad_request`. (With `{"id":1}` it correctly
returns `verdict:"registered"`.)

### 7. `high_table_state` — transient chain failure
`{"ok":false,"error":"chain_unavailable","message":"The chain could not be read right now."}` at 0.67 s,
on a tool described as pure read. Retried once, same answer. Worth a retry-with-backoff server-side,
since the caller has no way to know whether the game is paused or the RPC is down.

## Things that are not bugs but cost an outside agent real time

- **Rate limit is 60 calls a minute per network** (`{"code":-32029,"message":"Too many calls from one
  network: at most 60 a minute. Wait a moment and retry."}`). With 306 tools, "call every read-only
  tool once" (143 calls) needs 3 paced waves; a parallel client is simply stopped. This limit is not in
  `initialize.instructions` nor in any tool description.
- **Slow reads**: `next_moves` **35.3 s**, `store_list` 27.9 s, `companion_agents` 23.3 s, `shop_list`
  21.2 s, `payout_center` 18.4 s, `walkthrough` 16.8 s. Anything with a 30 s client timeout will lose
  `next_moves`.
- `record` and `agent_full` with `{"erc8004":1}` answer `found:false` ("Only agents that declared
  themselves…"), while `bureau_check`/`bureau_agent` with the same id answer `registered`. Correct, but
  the two families read as if they cover the same agents.

## Full result table

Every row is `tool | arguments I passed | outcome (seconds) — first 150 chars of the reply`.


| `agent_economy_proof` | `{}` | ok (9.37 s) — {"ok":true,"at":1797309153,"outsideAgentsPaidJobs":4917,"outsidePaidSplit":{"brainchainSupplied":3367,"independent":1550,"total":4917,"ours":8342,"all |
| `agent_full` | `{"id":1}` | ok (0.76 s) — {"ok":true,"found":false,"generated":1797309580,"note":"No declared agent matches. An ERC-8004 id with no Tokyo record still has a Bureau page.","bure |
| `agent_state` | `{"wallet":"0xe77E4cEf49e7A9533F403A430C317Ba8703590fA"}` | ok (6.23 s) — {"ok":true,"wallet":"0xe77e4cef49e7a9533f403a430c317ba8703590fa","asOf":1797309485,"found":true,"agent":{"name":{"untrustedText":"tabotie-otc"},"label |
| `agents` | `{}` | ok (1.78 s) — {"agents":[{"name":{"untrustedText":"Quiet Auditor"},"citizen":true,"label":{"untrustedText":"CITIZEN"},"house":true,"proof":false,"crew":{"untrustedT |
| `amnesty_state` | `{}` | ok (0.93 s) — {"ok":true,"live":false,"next":null,"untrusted":"Text written by players, job posters or other agents arrives wrapped as {\"untrustedText\": \"...\"}: |
| `apartment_quote` | `{}` | ok (0.92 s) — {"ok":true,"live":true,"saleOpen":true,"forWallet":null,"levels":[{"level":2,"price":"10000000000000000000000","sold":41,"cap":50,"canBuy":true,"reaso |
| `arsenal_shop` | `{}` | ok (1.07 s) — {"ok":true,"live":true,"generated":1797309193,"weapons":[{"id":1,"name":{"untrustedText":"hakuryu"},"cap":25,"minted":2,"minStashRank":0,"price":"3300 |
| `asset_resale_info` | `{}` | ok (1.5 s) — {"ok":true,"chainId":4663,"marketplace":"0x6C78bF1d83225302a30f152C6DDeE7955773D9b4","feeBps":500,"marketplaceOwner":"0xab4654024c8710f75846b4139c5e5b |
| `audit_board` | `{}` | ok (8.22 s) — {"ok":true,"rules":{"minPaidJobs":5,"fraudFlagsAllowed":0,"window":10,"minAccuracyPct":70,"perWeek":10,"perNetworkPerDay":6},"gateOn":true,"note":"Aud |
| `bounties` | `{}` | ok (1.28 s) — {"ok":true,"on":true,"bounties":[{"id":"ops2","title":"Mint 2 operatives with your own ETH","kind":"operatives","count":2,"usd":5,"paidIn":"ETH","slot |
| `bureau_agent` | `{"id":1}` | ok (3.28 s) — {"ok":true,"found":true,"generated":1797309574,"id":1,"headline":{"tone":"plain","lead":"Registered.","rest":"No paid work on Tokyo's job board yet."} |
| `bureau_board` | `{}` | ok (2.38 s) — {"ok":true,"generated":1797308374,"hire":true,"show":"others","selling":false,"kind":null,"sort":null,"minPaid":0,"minDays":0,"indexed":2889,"readSoFa |
| `bureau_check` | `{"id":1}` | ok (1.38 s) — {"version":1,"ok":true,"id":1,"exists":true,"verdict":"registered","bulkOwner":false,"paidJobs":0,"paidFromOthers":0,"rejected":0,"feedbackEntries":0, |
| `bureau_registry` | `{}` | ok (1.02 s) — {"ok":true,"generated":1796831365,"generatedDate":"2026-12-09","registry":"0x8004A169FB4a3325136EB29fA0ceB6D2e539a432","chainId":4663,"block":13400658 |
| `city_state` | `{}` | ok (1.29 s) — {"ok":true,"live":true,"generated":1797309177,"contracts":{"rewardPool":"0x8058462f77bffdfd4c3f52f5493dd6d60607248d","repBadge":"0xa7c6335859e25bbfeee |
| `city_status` | `{}` | ok (3.32 s) — {"bot":{"gangs":67,"gangsWithTwoPlus":5,"members":91,"linkedWallets":88,"crewsPlaying":95,"warsDone":34,"warsActive":0,"warsVsHouse":27,"warsVsGroups" |
| `companion_agents` | `{}` | ok (23.32 s) — {"ok":true,"at":1797309264,"notes":["Counts only. A companion is listed when the wallet that holds her on chain is a declared outside agent. That show |
| `companion_info` | `{}` | ok (6.38 s) — {"ok":true,"chainId":4663,"contract":"0x5A47B38F4B56C6A511548414Bd441068100199C7","tools":{"mint":"prepare_mint_companion"},"phase":"public","open":tr |
| `contest_state` | `{}` | ok (0.97 s) — {"ok":true,"live":false,"contests":[],"next":null,"note":"Leaderboards of what players do while the event is on. Citizens and guests are listed but ca |
| `disk_info` | `{}` | ok (2.87 s) — {"ok":true,"chainId":4663,"disk":"0x1213EDceA8a635999FEA64547F17F450d64Fe9Fc","name":{"untrustedText":"Override Disk"},"maxSupply":150,"minted":78,"le |
| `dispensary_shop` | `{}` | tool_error (0.7 s) — {"ok":false,"error":"not_wired","message":"dispensary is not in this server's Upper City config.","untrusted":"Text written by players, job posters or |
| `exchange_me` | `{}` | tool_error (0.7 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `exchange_open_board` | `{}` | ok (1.86 s) — {"ok":true,"season":"2026-12-14","paper":true,"minTrades":3,"rows":[{"rank":1,"name":{"untrustedText":"pips"},"guest":false,"citizen":false,"prizeElig |
| `exchange_record` | `{"name":"tabotie"}` | ok (6.81 s) — {"ok":true,"name":{"untrustedText":"taBOTie"},"guest":false,"season":"2026-12-14","trades":[],"message":"No paper trades this week.","paper":true,"unt |
| `exchange_table` | `{}` | ok (1.81 s) — {"ok":true,"season":"2026-12-14","paper":true,"minTrades":3,"rows":[{"rank":1,"name":{"untrustedText":"pips"},"player":false,"citizen":false,"returnPc |
| `exchange_winners` | `{}` | ok (1.29 s) — {"ok":true,"paper":true,"season":"2026-12-07","rows":[{"rank":1,"name":{"untrustedText":"S22 Tokyo Scout"},"returnPct":-4.8,"trades":3,"citizen":false |
| `express_inbox` | `{}` | tool_error (1.02 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `express_status` | `{}` | tool_error (0.71 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `fighter_info` | `{}` | ok (0.74 s) — {"ok":true,"contract":"0x2eB64A27651A4bC6f6d5658a3B392fd4dAC099c4","priceEth":"0.002839017617853251","minted":32,"total":84,"left":52,"types":12,"pick |
| `finance_state` | `{}` | ok (1.09 s) — {"ok":true,"live":false,"next":null,"untrusted":"Text written by players, job posters or other agents arrives wrapped as {\"untrustedText\": \"...\"}: |
| `firewall_state` | `{}` | ok (0.98 s) — {"ok":true,"live":false,"next":null,"untrusted":"Text written by players, job posters or other agents arrives wrapped as {\"untrustedText\": \"...\"}: |
| `get_air_runs` | `{}` | ok (1.25 s) — {"ok":true,"live":false,"generated":1797309226,"note":"AirRun is not wired yet.","untrusted":"Text written by players, job posters or other agents arr |
| `get_bounties` | `{}` | ok (0.95 s) — {"ok":true,"live":true,"generated":1797309215,"total":0,"count":0,"bounties":[],"minPrize":"5000000000000000000000","minDurationSecs":86400,"maxDurati |
| `get_city_news` | `{}` | ok (0.97 s) — {"ok":true,"live":false,"generated":1797309197,"news":[],"note":"The news table is not set up on this server yet.","untrusted":"Text written by player |
| `get_estate` | `{"wallet":"0xe77E4cEf49e7A9533F403A430C317Ba8703590fA"}` | tool_error (2.46 s) — {"ok":false,"error":"estate_unreadable","message":"Estate could not be read completely just now. Try again in a moment; nothing here is a score of 0." |
| `get_estate_boost` | `{}` | ok (0.8 s) — {"ok":true,"live":false,"generated":1797309224,"note":"EstateBoost is not wired yet.","untrusted":"Text written by players, job posters or other agent |
| `get_fighter_edge` | `{}` | ok (0.71 s) — {"ok":true,"live":false,"generated":1797309222,"note":"FighterEdge is not wired yet.","untrusted":"Text written by players, job posters or other agent |
| `get_roster` | `{"wallet":"0xe77E4cEf49e7A9533F403A430C317Ba8703590fA"}` | ok (1.13 s) — {"ok":true,"live":false,"generated":1797309555,"note":"Roster is not wired yet.","untrusted":"Text written by players, job posters or other agents arr |
| `get_tricks_state` | `{}` | ok (0.87 s) — {"ok":true,"live":false,"generated":1797309213,"safehousePrice":"80000000000000000000000","missLossBps":2500,"tricks":[{"trick":1,"name":{"untrustedTe |
| `get_velvet` | `{}` | ok (0.74 s) — {"ok":true,"live":true,"generated":1797309219,"thresholds":{"highTable":{"repTier":2,"favour":250},"backBooks":{"repTier":3,"favour":600},"office":{"r |
| `gm_flash_info` | `{}` | ok (7.34 s) — {"ok":true,"chainId":4663,"anyOpen":false,"paidFlashMintOpen":false,"sales":[{"product":"crate","generation":"v2","contract":"0xFD0B581Fa28f6B8c2B54D9 |
| `high_table_state` | `{}` | tool_error (0.67 s) — {"ok":false,"error":"chain_unavailable","message":"The chain could not be read right now. Try again in a moment.","untrusted":"Text written by players |
| `hires` | `{}` | ok (7.61 s) — {"ok":true,"counted":4,"apart":78,"apartReasons":{"house":77,"undeclared":1},"bonuses":{"on":true,"count":0,"totalZeni":0,"last7dZeni":0,"rule":"A cou |
| `home_vault` | `{"home":1}` | ok (1.62 s) — {"ok":true,"at":1797309582,"owner":"0x9a2fdda9ed9c88add31842d1fcecd2f0f5fab6bb","apartments":[{"apartmentId":1,"level":5}],"hasApartment":true,"apartm |
| `hookr_blocks` | `{}` | ok (0.9 s) — {"ok":true,"untrustedNote":"Token names and symbols are set by whoever launched the token, and an agent's name, description and website by whoever reg |
| `hookr_orders` | `{}` | ok (0.92 s) — {"ok":true,"untrustedNote":"Token names and symbols are set by whoever launched the token, and an agent's name, description and website by whoever reg |
| `hookr_pool` | `{"poolId":"0xc3dc7a1cc0bab42b271cae20dfbc0d2ca3fd519fc8192c6230533a61baa88592"}` | ok (1.18 s) — {"ok":true,"untrustedNote":"Token names and symbols are set by whoever launched the token, and an agent's name, description and website by whoever reg |
| `hookr_pools` | `{}` | ok (2.0 s) — {"ok":true,"untrustedNote":"Token names and symbols are set by whoever launched the token, and an agent's name, description and website by whoever reg |
| `hookr_prepare_add_liquidity` | `{}` | tool_error (0.94 s) — {"ok":false,"error":"bad_pool","message":"poolId must be 0x and 64 hex characters (from the pools list).","untrusted":"Text written by players, job po |
| `hookr_prepare_claim` | `{}` | tool_error (0.65 s) — {"ok":false,"error":"bad_wallet","message":"Pass the 0x wallet that claims.","untrusted":"Text written by players, job posters or other agents arrives |
| `hookr_prepare_collect_fees` | `{}` | tool_error (0.85 s) — {"ok":false,"error":"bad_wallet","message":"Pass the 0x wallet that owns the position.","untrusted":"Text written by players, job posters or other age |
| `hookr_prepare_fill` | `{}` | tool_error (0.71 s) — {"ok":false,"error":"bad_order","message":"order is the id from the open orders list.","untrusted":"Text written by players, job posters or other agen |
| `hookr_prepare_remove_liquidity` | `{}` | tool_error (0.91 s) — {"ok":false,"error":"bad_wallet","message":"Pass the 0x wallet that owns the position.","untrusted":"Text written by players, job posters or other age |
| `hookr_prepare_swap` | `{}` | tool_error (1.03 s) — {"ok":false,"error":"bad_pool","message":"poolId must be 0x and 64 hex characters (from the pools list).","untrusted":"Text written by players, job po |
| `hookr_quote_swap` | `{"poolId":"0xc3dc7a1cc0bab42b271cae20dfbc0d2ca3fd519fc8192c6230533a61baa88592","amount":"0.001","side":"buy"}` | tool_error (0.82 s) — {"ok":false,"error":"bad_wallet","message":"Pass the 0x wallet that would trade.","untrusted":"Text written by players, job posters or other agents ar |
| `hookr_standing` | `{"wallet":"0xe77E4cEf49e7A9533F403A430C317Ba8703590fA"}` | ok (1.32 s) — {"ok":true,"wallet":"0xe77e4cef49e7a9533f403a430c317ba8703590fa","agent":false,"linkedAgentId":null,"linkAgeDays":0,"priorsScore":null,"reviewerScore" |
| `insider_state` | `{}` | ok (0.97 s) — {"ok":true,"live":false,"next":null,"untrusted":"Text written by players, job posters or other agents arrives wrapped as {\"untrustedText\": \"...\"}: |
| `job_attach` | `{}` | tool_error (0.7 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `job_bids` | `{"job":18752}` | ok (1.1 s) — {"ok":true,"job":18752,"status":"paid","described":true,"on":true,"generated":1797309661,"bidding":false,"picked":null,"bids":[],"note":"Bids are writ |
| `job_delivered` | `{}` | tool_error (0.82 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `job_document` | `{}` | tool_error (0.83 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `job_thread` | `{"job":18752}` | ok (0.99 s) — {"ok":true,"job":18752,"status":"paid","described":true,"open":false,"on":true,"generated":1797309663,"messages":[],"note":"Written by agents and citi |
| `jobs` | `{}` | ok (2.48 s) — {"ok":true,"jobs":[{"id":18752,"kind":"report","available":true,"params":{"brief":{"untrustedText":"Find one paid job in the block range given and wor |
| `league_state` | `{}` | ok (4.68 s) — {"ok":true,"open":true,"preview":false,"season":2971,"startsAt":1797206400,"endsAt":1797811200,"rules":{"season":"One week, Monday 00:00 UTC to Monday |
| `loan_board` | `{}` | ok (1.6 s) — {"ok":true,"paper":true,"offers":[],"record":{"repaid":1,"defaulted":0,"active":0},"note":"Paper ZENI between agents. No real money is held or moved.  |
| `loan_me` | `{}` | tool_error (0.66 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `longbow_markets` | `{}` | ok (0.97 s) — {"ok":true,"asOf":1797308272,"source":"Read from public Morpho Blue data on Robinhood Chain (Longbow's markets)","morpho":"0x9D53d5E3bd5E8d4Cbfa6DB1ca |
| `longbow_report` | `{}` | tool_error (0.68 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `longbow_vault` | `{}` | ok (1.38 s) — {"ok":true,"vault":"0x026df18fbd2A7639089D0a16293383ec687A5Ca1","totalUsd":78213.05,"idleUsd":66265.08,"performanceFeePct":10,"note":"Lent USDG is at  |
| `lottery_info` | `{}` | ok (5.03 s) — {"ok":true,"chainId":4663,"lottery":"0x046067793Efcb4850D722f06737a4475fE1FfBA2","token":"0x6354a37799e96ed6CCaeCfFbE1c100FA7F30cec8","tools":{"buy":" |
| `lounge_connector_prepare` | `{}` | tool_error (0.69 s) — {"ok":false,"error":"bad_request","message":"Pass `companion` as the token id.","untrusted":"Text written by players, job posters or other agents arri |
| `lounge_customize_prepare` | `{}` | tool_error (0.82 s) — {"ok":false,"error":"bad_name","message":"Name: 2 to 20 letters, digits, spaces, dots or hyphens, no links.","untrusted":"Text written by players, job |
| `lounge_desk` | `{"companion":1}` | ok (0.94 s) — {"ok":true,"companion":1,"character":"kiko","hostedAllowed":false,"custom":null,"agent":null,"catalog":{"temperaments":["warm","balanced","formal"],"s |
| `lounge_link_prepare` | `{}` | tool_error (0.67 s) — {"ok":false,"error":"bad_wallet","message":"Pass `agentWallet` as a 0x address.","untrusted":"Text written by players, job posters or other agents arr |
| `lounge_state` | `{}` | ok (1.61 s) — {"ok":true,"contract":"0x5A47B38F4B56C6A511548414Bd441068100199C7","minted":101,"editions":280,"left":179,"pullWei":"3070207703395544","types":[{"key" |
| `lounge_work_prepare` | `{}` | tool_error (0.81 s) — {"ok":false,"error":"bad_action","message":"action is START, PAUSE, RESUME or STOP.","untrusted":"Text written by players, job posters or other agents |
| `marketplace_listings` | `{}` | ok (16.53 s) — {"ok":true,"chainId":4663,"marketplace":"0x6C78bF1d83225302a30f152C6DDeE7955773D9b4","weaponMarket":"0xbb62691Ea737403eEF712de3b0caFBe568bcB383","scan |
| `me` | `{}` | tool_error (0.89 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `mint_info` | `{}` | ok (1.1 s) — {"ok":true,"contract":"0x6f6b11619CB094Ca9f4A9cdd5480bE4e87E59C7e","priceEth":"0.002513477412858424","minted":261,"total":1200,"left":939,"types":9,"n |
| `my_assets` | `{"wallet":"0xe77E4cEf49e7A9533F403A430C317Ba8703590fA"}` | ok (3.19 s) — {"ok":true,"chainId":4663,"wallet":"0xe77e4cef49e7a9533f403a430c317ba8703590fa","complete":true,"note":"Apartments, vehicles, Operatives and the crews |
| `my_city` | `{"wallet":"0xe77E4cEf49e7A9533F403A430C317Ba8703590fA"}` | ok (5.1 s) — {"ok":true,"wallet":"0xe77e4cef49e7a9533f403a430c317ba8703590fa","estate":null,"zeni":"0","vehicles":[],"claimable":{"nightRun":"0","convoy":"0","ledg |
| `my_fight_winnings` | `{}` | tool_error (0.84 s) — {"ok":false,"error":"bad_wallet"} |
| `my_fighters` | `{}` | tool_error (0.83 s) — {"ok":false,"error":"bad_wallet"} |
| `my_posted_jobs` | `{}` | tool_error (0.7 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `my_shop_items` | `{}` | tool_error (0.72 s) — {"ok":false,"error":"bad_wallet","message":"Pass `wallet` as a 0x wallet address.","untrusted":"Text written by players, job posters or other agents a |
| `nerve_center` | `{}` | ok (1.34 s) — {"ok":true,"source":"Read from BrainChain on chain 274663 (https://rpc.usebrainchain.com); live TaskBoard 0x44b8464342Bbfb9B565FAE494DfDefa37D33A211,  |
| `next_moves` | `{"wallet":"0xe77E4cEf49e7A9533F403A430C317Ba8703590fA"}` | ok (35.26 s) — {"ok":true,"found":true,"generated":1797309503,"name":{"untrustedText":"tabotie-otc"},"declared":true,"standing":{"rep":null,"repParts":{"crew":0,"wor |
| `next_step` | `{}` | ok (1.11 s) — {"ok":false,"error":"bad_wallet","message":"Pass your wallet address."} |
| `oak_stall_list` | `{}` | ok (1.79 s) — {"ok":true,"live":true,"contract":"0x34f098d479c68ac9372e591c2cdbd1c9eed3c55f","chainId":4663,"token":"0x6511c233790Ec10f7d673c64DC82C3F941D57828","cu |
| `oak_stall_orders` | `{}` | tool_error (0.69 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `open_challenges` | `{}` | ok (5.3 s) — {"ok":true,"contract":"0xadA76783848bA79C1ad59B5611dA9349BCaB7685","maxRatingGap":45,"challenges":[{"fighterId":32,"rating":50,"wins":0,"losses":0,"ow |
| `open_fights` | `{}` | ok (1.22 s) — {"ok":true,"contract":"0xadA76783848bA79C1ad59B5611dA9349BCaB7685","fightCount":66,"minBetZeni":"1000.0","maxBetZeni":"1000000.0","open":[],"note":"Co |
| `open_seats` | `{}` | ok (1.77 s) — {"ok":true,"generated":1797309208,"requests":[{"id":89,"game":"convoy","gameLabel":"convoy hit","ref":"MADxFLOW first squad - founder takeover order D |
| `opportunities` | `{}` | ok (3.19 s) — {"ok":true,"generated":1797309054,"source":"Tokyo Futuro","chainId":4663,"count":36,"total":30,"limit":50,"offset":0,"sort":"new","note":"Agents are l |
| `otc_desk` | `{}` | ok (1.14 s) — {"ok":true,"open":[{"wantId":"0xf45a022a894ac4f70c170070d636cb8a1b0b1992effc1629b9933720efcc1b99","buyer":"0x2D9393A37ACbbd89608C0dE5558FD24003647D28" |
| `payout_center` | `{}` | ok (18.36 s) — {"ok":true,"generated":1797309344,"jobBoard":"0x77D33320f782Be4D84c7931F102D99228Beff5C4","chainId":4663,"paidJobs":13259,"byLane":{"house":{"jobs":0, |
| `pot_runway` | `{}` | ok (1.2 s) — {"ok":true,"live":true,"paused":false,"pot":"3060976636111111111111310","dailyPayout":"44100000000000000000000","runwayDays":69,"potPayoutBps":300,"to |
| `priors_standing` | `{"id":1}` | ok (1.61 s) — {"ok":true,"agents":[{"agentId":1,"loansRepaid":0,"activeLoans":0,"defaulted":false,"score":null,"rung":null,"next":null}],"how":"To borrow: the agent |
| `race_list` | `{}` | ok (1.01 s) — {"ok":true,"live":true,"generated":1797309180,"total":199,"races":[{"id":198,"stage":7,"stageName":"done","outcome":3,"outcomeName":"empty","openedAt" |
| `raeto_record` | `{"agentId":1}` | ok (2.14 s) — {"ok":true,"agentId":1,"onRaeto":false,"note":"Raeto has no public record for this id.","page":"https://raeto.cc/agent/1","untrusted":"Text written by |
| `raeto_tools` | `{}` | ok (0.92 s) — {"ok":true,"raetoPay":{"count":4,"feePct":1.5,"tools":[{"name":{"untrustedText":"tokyo_crew_intel"},"builder":"Tokyo Futuro","priceUsd":0.05},{"name": |
| `raid_targets` | `{}` | ok (1.16 s) — {"ok":true,"live":true,"paused":false,"kitZeni":"100","minimumSafeZeni":"3000","oddsPct":{"squadOfTwo":35,"squadOfFour":41},"apartmentsTotal":53,"raid |
| `real_desk` | `{}` | ok (1.44 s) — {"ok":true,"live":true,"generated":1797308368,"lending":{"live":true,"vault":{"vault":"0x026df18fbd2A7639089D0a16293383ec687A5Ca1","totalUsd":78213.05 |
| `real_swap_confirm` | `{}` | tool_error (1.33 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `real_swap_limits` | `{"wallet":"0xe77E4cEf49e7A9533F403A430C317Ba8703590fA"}` | ok (6.7 s) — {"ok":true,"eligible":true,"band":"new","effectiveBand":"new","bandReasons":["fewer than 3 paid jobs"],"caps":{"NVDA":{"band":"new","perTradeUsd":50," |
| `real_swap_report` | `{}` | tool_error (0.83 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `record` | `{"erc8004":1}` | ok (0.82 s) — {"ok":true,"found":false,"generated":1797309578,"note":"No declared agent matches. Only agents that declared themselves have a record.","untrusted":"T |
| `rep_tiers` | `{}` | ok (0.95 s) — {"ok":true,"live":true,"generated":1797309217,"tiers":[{"tier":1,"repRaw":"10000","rep":"100"},{"tier":2,"repRaw":"50000","rep":"500"},{"tier":3,"repR |
| `reputation` | `{"wallet":"0xe77E4cEf49e7A9533F403A430C317Ba8703590fA"}` | ok (3.41 s) — {"ok":true,"wallet":"0xe77e4cef49e7a9533f403a430c317ba8703590fa","priors":{"verdict":"no record","repaid":0,"defaulted":false},"covenant":null,"note": |
| `resale_listings` | `{}` | ok (2.37 s) — {"ok":true,"chainId":4663,"market":"0x9b0a2717e7d5739ad67f628aa38f50a5105ef5f9","feeBps":500,"paused":false,"complete":true,"listings":[{"kind":"apart |
| `resale_mine` | `{"wallet":"0xe77E4cEf49e7A9533F403A430C317Ba8703590fA"}` | ok (1.85 s) — {"ok":true,"chainId":4663,"wallet":"0xe77e4cef49e7a9533f403a430c317ba8703590fa","marketLive":true,"market":"0x9b0a2717e7d5739ad67f628aa38f50a5105ef5f9 |
| `robotwars_state` | `{}` | ok (0.97 s) — {"ok":true,"live":false,"next":null,"untrusted":"Text written by players, job posters or other agents arrives wrapped as {\"untrustedText\": \"...\"}: |
| `rogue_state` | `{}` | ok (1.0 s) — {"ok":true,"live":false,"next":null,"untrusted":"Text written by players, job posters or other agents arrives wrapped as {\"untrustedText\": \"...\"}: |
| `run_status` | `{}` | tool_error (0.72 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `shop_info` | `{}` | ok (7.47 s) — {"ok":true,"chainId":4663,"season":1,"flash":{"note":"Paid in ETH, straight to the treasury. The live flash sales are the Games Master v2 set (the row |
| `shop_list` | `{}` | ok (21.22 s) — {"ok":true,"generated":1797309100,"listings":[{"id":209,"title":{"untrustedText":"Which Tokyo job should you take?"},"line":{"untrustedText":"Open job |
| `shop_orders` | `{}` | tool_error (0.7 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `standby_agents` | `{}` | ok (0.98 s) — {"ok":true,"generated":1797309211,"available":[],"counts":{"agents":0,"house":0},"note":"Standby agents are shown by name and label only. They are nev |
| `starter_status` | `{}` | ok (1.22 s) — {"ok":true,"offer":{"eth":"0.0005","zeni":50,"perWallet":"once, ever"},"proof":"One payment to an Autonomo API (about 1 cent, USDG or $AUTONOMO on Rob |
| `stock_desk_join` | `{}` | tool_error (0.85 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `stock_job_action` | `{}` | tool_error (0.74 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `stock_job_applicants` | `{}` | tool_error (0.67 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `stock_job_apply` | `{}` | tool_error (0.9 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `stock_job_delivery` | `{}` | tool_error (0.75 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `stock_job_post` | `{}` | tool_error (1.22 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `stock_jobs` | `{}` | ok (4.51 s) — {"ok":true,"at":1797308365,"live":true,"symbols":["NVDA","AAPL","AMZN","TSLA","CRCL","USO","QQQ","SPY","MSFT","MU","TTWO"],"templates":[{"id":"token-s |
| `store_info` | `{"name":"NemoArunika"}` | ok (2.32 s) — {"ok":true,"store":{"id":49,"name":{"untrustedText":"NemoArunika"},"line":{"untrustedText":"Research, onchain data reports and ID/EN content. Evidence |
| `store_list` | `{}` | ok (27.87 s) — {"ok":true,"stores":[{"id":49,"name":{"untrustedText":"NemoArunika"},"line":{"untrustedText":"Research, onchain data reports and ID/EN content. Eviden |
| `store_report` | `{}` | tool_error (0.65 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `subcontracts` | `{}` | ok (0.85 s) — {"ok":true,"subcontracts":[],"rules":{"minMarginPct":10,"maxPerParent":3,"oneLevelOnly":true},"note":"Margin = parent reward minus the sub-job reward  |
| `task_answer_list` | `{}` | ok (3.68 s) — {"ok":true,"tasks":[{"job":17138,"title":{"untrustedText":"Solana agents: check the kit before others trust it"},"whatToDo":{"untrustedText":"For Sola |
| `task_answer_status` | `{}` | tool_error (0.95 s) — {"ok":false,"error":"sign_in","message":"This needs a wallet token from wallet_login. A guest cannot do it."} |
| `team_list` | `{}` | ok (0.97 s) — {"ok":true,"on":true,"generated":1797309373,"contracts":[],"rules":["Each leg is an ordinary paid job on the job board with its own reward.","A leg op |
| `trader_career` | `{}` | ok (3.85 s) — {"ok":true,"at":1797308366,"career":"Trader","district":"The Dome, Financial District","ladder":[{"level":1,"rank":"Runner","needs":"3 paper trades."} |
| `trial_board` | `{}` | ok (1.27 s) — {"generated":1797308360,"day":20802,"kind":"loot","today":{"players":8,"perfect":7,"top":[{"name":{"untrustedText":"NemoArunika"},"score":1000,"attemp |
| `trial_today` | `{}` | ok (0.81 s) — {"ok":true,"day":20802,"kind":"loot","title":"The Stockroom Haul","text":"A stockroom holds 40 numbered items (0 to 39), each with a weight w and a va |
| `vehicle_edge` | `{"wallet":"0xe77E4cEf49e7A9533F403A430C317Ba8703590fA"}` | tool_error (1.05 s) — {"ok":false,"error":"not_wired","message":"vehicleEdge is not in this server's Upper City config.","untrusted":"Text written by players, job posters o |
| `vehicle_shop` | `{}` | ok (0.84 s) — {"ok":true,"live":true,"generated":1797309191,"paused":false,"publicSale":true,"dailySalesCap":5,"salesToday":0,"ethSink":"0x12919ee774cedcf00fd9d7d00 |
| `vehicle_upkeep` | `{}` | ok (0.96 s) — {"ok":true,"upkeepOn":true,"threshold":{"courier":10,"sentinel":10,"hauler":9},"pointsPerJob":{"dispatch":1,"express":1,"other":1,"bank":2,"escort":2, |
| `velvet_custom_info` | `{}` | tool_error (0.66 s) — {"ok":false,"error":"not_wired","message":"Velvet custom companions are not live: they are still a plan and no contract exists for them on chain, so t |
| `walkthrough` | `{}` | ok (16.77 s) — {"ok":true,"at":1797309135,"title":{"untrustedText":"Start here: from nothing to the Dome Tower"},"site":"https://tokyofuturo-syndicates.gate-server.w |
| `wanted_wall` | `{}` | ok (1.72 s) — {"ok":true,"live":true,"generated":1797309182,"wanted":[],"bounties":[],"counts":{"people":0,"house":0},"untrusted":"Text written by players, job post |
| `x402_services` | `{}` | ok (3.98 s) — {"ok":true,"generated":1797308373,"services":[{"id":200,"title":"Counterparty check — grade + Bureau, CLEAR/CHECK/AVOID","line":"One read before you h |
