# Groomer.io API integration and MCP server: connect Groomer.io to ChatGPT, Claude and any AI agent

**Groomer.io API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Groomer.io account.** Groomer.io has no official MCP server and no ChatGPT or Claude app, and no public API we could find (checked 27 Nov 2026). Cotlet.dev connects your own signed-in Groomer.io account to any AI agent, so you ask in plain words and the AI helps you find clients overdue for a groom, sort online requests, check no-shows and deposits and add up commission and tips.

## What you can ask

> List clients whose last groom was more than 6 weeks ago and who have no future appointment, with pet name, phone and usual service. Draft a rebook text for each and send nothing.

> Look at tomorrow's calendar for each groomer. Flag overlaps, a big breed in a short slot and groomers with more dogs than the slot limit, and suggest what to move.

> List open online requests with the pet, service and requested time range. Mark requests for days I marked full. Draft a confirm, decline or reschedule text for each. Confirm only after I say yes.

> List this month's no-shows and late cancels with the client, the deposit status and whether a card is on file. Do not charge or refund anything.

> Give me last week's revenue by service and by groomer, tips and deposits received, compared with the week before.

## What owners of mobile grooming vans and single-location grooming salons ask their AI to do in Groomer.io

From owners of mobile grooming vans and single-location grooming salons' posts on Reddit, forums, review sites and the Groomer.io help center (checked 27 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Who is overdue for a groom and has nothing booked | "List clients whose last groom was more than 6 weeks ago and who have no future appointment, with pet name, phone and usual service. Draft a rebook text for each and send nothing." | Weekly |
| Check tomorrow's calendar for impossible days | "Look at tomorrow's calendar for each groomer. Flag overlaps, a big breed in a short slot and groomers with more dogs than the slot limit, and suggest what to move." | Daily |
| Answer new online requests | "List open online requests with the pet, service and requested time range. Mark requests for days I marked full. Draft a confirm, decline or reschedule text for each. Confirm only after I say yes." | When you ask |
| No-shows, late cancels and deposits | "List this month's no-shows and late cancels with the client, the deposit status and whether a card is on file. Do not charge or refund anything." | When you ask |
| Weekly numbers in one answer | "Give me last week's revenue by service and by groomer, tips and deposits received, compared with the week before." | Weekly |
| Commission and tips per groomer | "Add up each groomer's commission and tips for the last two weeks from completed appointments and give me a table I can send to my bookkeeper." | Your own endpoint, called from a sheet or n8n |
| Mass text to clients who stopped coming | "Draft a text campaign to clients not groomed in 8 weeks in my zip codes, starting with my company name, and show the audience size and price. I pay and send it myself." | When you ask |
| Client list out to a sheet or another tool | "Export every client with pet names, last visit and next appointment to a sheet so I can use it for my voice assistant or my bookkeeping." | Your own endpoint, called from a sheet or n8n |
| New client forms and vaccinations | "Which new clients booked in the last week have not completed the intake requirements or have no vaccination note? List them and draft a reminder for each." | Daily |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Groomer.io API

Groomer.io has no public API we could find; the only integrations its pricing page lists are Clover and Square for payments (checked 27 Nov 2026). With Cotlet.dev you build your own Groomer.io API: show your AI agent a job once in your signed-in Groomer.io account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/groomerio

Endpoints you can build in a few minutes (none of them exists until you build it):

- `overdue-clients`: Clients with no groom in N weeks and no future appointment
- `open-online-requests`: Open requests with the pet, the service and the time range
- `groomer-commission`: Commission and tips per groomer for a period
- `client-list`: Every client with pet names, last visit and next appointment as a list you keep
- `rebook-texts`: Send a rebook text to a client after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/overdue-clients`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Groomer.io tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"groomerio":{"command":"uvx","args":["groomerio-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t groomerio-mcp .
docker run -i --rm -e COTLET_API_KEY groomerio-mcp
```

Tools: `groomerio_guide`, `groomerio_status`, `groomerio_open`, `groomerio_read`, `groomerio_click`, `groomerio_type`, `groomerio_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install groomerio-mcp        # or run it once: uvx groomerio-mcp connect
groomerio-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 groomerio_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 groomerio_agent.py status    # is Groomer.io ready in your Cotlet.dev account
python3 groomerio_agent.py guide     # Groomer.io screens and sign-in link
python3 groomerio_agent.py read      # open Groomer.io, read the page, close the browser
python3 groomerio_agent.py tools     # list Cotlet.dev tools
python3 groomerio_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Groomer.io

These are real jobs Groomer.io users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Groomer.io account.

### Rebooking and campaigns

#### Can ChatGPT or Claude tell me who is overdue for a groom and has nothing booked in Groomer.io?

Yes. Groomer.io's Campaigns screen has a Hasn't been groomed since audience. With Cotlet, ChatGPT or Claude reads your customers and calendar, lists overdue clients with no future appointment, with pet, phone and usual service, and drafts a rebook text for each. Nothing is sent until you say yes.

Ask your agent: "List Groomer.io clients whose last groom was over 6 weeks ago with no future appointment, with pet name, phone and usual service. Draft a rebook text for each. Send nothing."

As an API endpoint: Yes. Do the check once with your agent in Cotlet and save it as an endpoint, then call it every Monday from n8n, Make or Zapier to get the overdue list in Slack or email.

#### Can ChatGPT or Claude prepare a mass text to clients who stopped coming to my Groomer.io salon?

Yes. Groomer.io sends campaigns itself and shows the audience size and price. With Cotlet, your agent picks clients not groomed in 8 weeks in your zip codes and drafts the text, starting with your company name, as a list or Google Sheet. You pay and send it yourself. Cotlet does not pay or send texts.

Ask your agent: "Draft a Groomer.io text campaign for clients not groomed in 8 weeks in my zip codes, starting with my company name. Show the audience size and price."

### Calendar and requests

#### Can ChatGPT or Claude check tomorrow's calendar for impossible days in Groomer.io?

Yes. With Cotlet, ChatGPT or Claude reads tomorrow's Groomer.io calendar for each groomer, flags overlaps, a big breed in a short slot and groomers with more dogs than the slot limit, and suggests what to move. Nothing moves until you say yes.

Ask your agent: "Look at tomorrow's Groomer.io calendar for each groomer. Flag overlaps, a big breed in a short slot and more dogs than the slot limit, and suggest what to move."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier to get the flagged days by email.

#### Can ChatGPT or Claude answer new online requests in Groomer.io for me?

Yes. With Cotlet, your agent opens Online Requests in your Groomer.io account, lists each with pet, service and requested time range, marks days you set as full and drafts a confirm, decline or reschedule text. Nothing is confirmed or sent until you say yes.

Ask your agent: "List open Groomer.io online requests with pet, service and time range. Mark requests for days I marked full. Draft a confirm, decline or reschedule text for each."

As an API endpoint: Yes. Save the open-request list as an endpoint in Cotlet and call it every hour from n8n, Make or Zapier to get new requests in Slack.

### No-shows and deposits

#### Can ChatGPT or Claude list no-shows, late cancels and deposits in Groomer.io?

Yes. With Cotlet, ChatGPT or Claude reads this month's appointments and the Deposit Status report in your Groomer.io account and lists no-shows and late cancels with the client, deposit status and whether a card is on file. It charges and refunds nothing.

Ask your agent: "List this month's Groomer.io no-shows and late cancels with the client, deposit status and whether a card is on file. Do not charge or refund anything."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get last week's no-shows in your inbox.

### Reports and payroll

#### Can ChatGPT or Claude give me my weekly numbers from Groomer.io in one answer?

Yes. Groomer.io's Transaction Summary report states it cannot be exported. With Cotlet, your agent reads the reports in your signed-in account and gives you last week's revenue by service and by groomer, tips and deposits, compared with the week before, as a table or Google Sheet. An automation can run it every Monday in the cloud.

Ask your agent: "Give me last week's Groomer.io revenue by service and by groomer, tips and deposits received, compared with the week before."

As an API endpoint: Yes. Save the weekly read as an endpoint in Cotlet that returns JSON, and call it every Monday from n8n, Make or Zapier to post it in Slack.

#### Can ChatGPT or Claude add up commission and tips per groomer in Groomer.io?

Yes. Groomer.io has Payroll Management with Time Sheets and Service Commissions. With Cotlet, your agent reads completed appointments for the last two weeks, adds up each groomer's commission and tips and gives you a table you can send to your bookkeeper.

Ask your agent: "Add up each Groomer.io groomer's commission and tips for the last two weeks from completed appointments and give me a table for my bookkeeper."

As an API endpoint: Yes. Save the commission table as an endpoint in Cotlet and call it every second Friday from n8n, Make or Zapier to email it to your bookkeeper.

### Clients and forms

#### Can ChatGPT or Claude get my Groomer.io client list out to a sheet or another tool?

Yes. Groomer.io's help centre shows no customer export. With Cotlet, your agent reads the customers and pets in your signed-in account and fills a sheet with each client, pet names, last visit and next appointment. It is a copy you keep. Nothing changes in Groomer.io.

Ask your agent: "Export every Groomer.io client with pet names, last visit and next appointment to a sheet I can use for my bookkeeping."

As an API endpoint: Yes. Save the client read as an endpoint in Cotlet and call it every month from n8n, Make or Zapier to refresh a Google Sheet or feed your voice assistant.

#### Can ChatGPT or Claude check new client forms and vaccinations in Groomer.io?

Yes. Groomer.io's Online Scheduling has an intake page and requirements. With Cotlet, your agent reads clients who booked in the last week, lists those who have not completed the requirements or have no vaccination note and drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "Which Groomer.io clients booked in the last week have not completed the intake requirements or have no vaccination note? List them and draft a reminder for each."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the list by email.

## Questions from Groomer.io users

**Does Groomer.io have an API?**

Groomer.io has no public API we could find; the only integrations its pricing page lists are Clover and Square for payments (checked 27 Nov 2026). With Cotlet.dev you build your own Groomer.io API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/groomerio

**How do I connect Groomer.io to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Groomer.io once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Groomer.io API key.

**Is there a way to use Claude with Groomer.io?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Groomer.io account.

**Is there a Groomer.io MCP server?**

Groomer.io has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Groomer.io account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Groomer.io have an API or MCP server I can use for my grooming business?**

Groomer.io has no official MCP server and no public API or Zapier app that we could find (checked 27 Nov 2026). Cotlet.dev works in your Groomer.io account in a browser, with no key.

**Can ChatGPT or Claude send my Groomer.io reminders or book appointments?**

They can read your calendar and draft messages. Confirming appointments and sending texts happen after you approve, because those reach your clients.

## Find it on

- [Groomer.io on Cotlet.dev](https://cotlet.dev/integrations/mcp/groomerio?utm_source=github&utm_medium=readme&utm_campaign=groomerio&utm_content=find)
- [PyPI package groomerio-mcp](https://pypi.org/project/groomerio-mcp/)
- [Odel](https://odel.app/modules/cotlet/groomerio)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/groomerio/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/groomerio?utm_source=github&utm_medium=readme&utm_campaign=groomerio

Start free: https://cotlet.dev/signup?app=groomerio&utm_source=github&utm_medium=readme&utm_campaign=groomerio
