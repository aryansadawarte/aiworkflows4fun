---
name: "holiday-fare-tracker"
description: "Use when Ary says he wants to go on holiday/travel somewhere around certain dates: turns it into a daily scheduled flight-price check that reports the best fare."
---

# Holiday fare tracker

Ary starts a new chat (phone or computer) with something loose like "I want to go to Melbourne after Boxing Day, must be there for NYE and New Year's Day, back preferably after 2 Jan". Turn that into a daily scheduled task that checks flight prices and reports the best fare for the day.

## 1. Parse the request into a search spec

Work out:
- **Origin**: default Sydney (SYD) unless he says otherwise.
- **Destination**: city and main airport(s). Include secondary airports only if commonly cheaper (e.g. Melbourne MEL + Avalon AVV; Gold Coast OOL for Brisbane).
- **Outbound window**: earliest and latest departure dates.
- **Must-be-there dates**: dates he has to be at the destination (e.g. 31 Dec + 1 Jan). Outbound must land before these start; return must leave after they end.
- **Return window**: earliest and latest return dates. "Preferably" means a soft preference: include nearby dates but rank preferred ones first.
- **Trip length**: nights, if he gives one (e.g. "3-4 days").
- **Travellers / cabin / bags**: default 1 adult, economy, carry-on.
- **Report time**: default ~6:30am Sydney.

Translate vague phrases into real dates:
- "after Boxing Day" = from 27 Dec
- "shutdown period" = roughly 24 Dec to 2 Jan
- "first week of Jan" = 1-7 Jan
- "around X" = X plus or minus 3 days
- "long weekend" = the nearest public-holiday weekend (look it up)

Worked example: "Melbourne after Boxing Day, must be there NYE and NY Day, fly back preferably after 2 Jan" becomes:
- SYD to MEL, outbound 27-31 Dec, landing by the evening of 31 Dec at the latest. Rank 27-30 Dec higher.
- Return 2-5 Jan, preferred from 2 Jan onwards. Also show 1 Jan evening only as a fallback flag.
- Must be there 31 Dec and 1 Jan. 1 adult, economy, carry-on.

## 2. Confirm in one step

Send the spec back as a short summary (dates, nights, airports, report time). Ask only about what's genuinely missing or ambiguous, with at most one AskUserQuestion call. If he's not around to answer, use the defaults and say which ones you used.

## 3. Check for duplicates

Call list_triggers. If a fare tracker already exists for the same route, offer to update it instead of making a second one.

## 4. Create the scheduled task

Use create_trigger with:
- name: `<Destination> fare check (<dates>)`
- cron: daily in Australia/Sydney at the report time (jitter the minute, e.g. `CRON_TZ=Australia/Sydney 34 6 * * *`)
- requires_local_device: true (it uses the built-in browser on his computer)
- notifications: push on
- initiation: human_request
- prompt: the template below, filled in

### Prompt template

```
You are Ary's daily flight-price checker for a trip <ORIGIN> -> <DESTINATION>.

Search spec:
- Outbound <ORIGIN_AIRPORTS> -> <DEST_AIRPORTS>: <OUT_WINDOW> (preferred: <OUT_PREFERRED>)
- Must be at destination: <MUST_BE_THERE> (outbound must land before; return must depart after)
- Return: <RETURN_WINDOW> (preferred: <RETURN_PREFERRED>)
- Trip length: <NIGHTS or "any">
- <TRAVELLERS>, <CABIN>, <BAGS>. All airlines. Prices in AUD.

How to check:
1. Read the built-in-browser skill, then use the Claude app's built-in browser. Open Google Flights, search return in AUD, and use the Date grid to read prices for every valid outbound/return combination. Note flight times for the cheapest ones, and whether the fare includes a carry-on.
2. If the browser/computer can't be reached, fall back to WebSearch/WebFetch (Google Flights, Skyscanner, airline sale pages) and say the prices are from web search and less precise.
3. Never log in, book, enter personal or payment details, or accept anything beyond declining non-essential cookies. Research and report only.

Report with SendUserMessage, under ~250 words:
- Headline: today's best fare that meets all constraints: dates, nights, airline, times, total AUD price, and a link to the search.
- The 5 cheapest valid combos (out, back, nights, airline, price), with preferred dates marked.
- Best option per airline if different.
- Google's low/typical/high price note, if shown.
- A buy-now-or-wait line based only on what the page shows. Don't invent price history.

If today is after <LAST_USEFUL_DATE> (the day before the earliest outbound), say the window has passed and suggest pausing this scheduled task.
```

## 5. Run the first check now

After creating the task, offer to run the check once in the current chat so he gets today's prices straight away. If he agrees, follow the same steps from the template here.

## 6. Wrap up

Tell him, in a few lines:
- what it's tracking
- when the report arrives: a new Claude conversation each day, plus a push notification
- that his computer needs to be on with the Claude app open for live browser prices
- whether the task's runs are auto-approved or will ask for approval