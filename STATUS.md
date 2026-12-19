# ApplyNow server status

Written 2026-12-19T20:59:28.889Z (UTC); code 29bbfffa on main.

```
runs since Dec 18, 3:59 PM EST: 213
  boards.yml       3 ok; last Dec 19, 1:09 PM on 50bf890d
  discover.yml     4 ok, 1 FAILED; last Dec 19, 2:00 PM on 50bf890d
  feeds.yml        2 ok; last Dec 19, 9:29 AM on 704c183f
  icims.yml        0 ok, 1 FAILED; last Dec 18, 4:36 PM on 50bf890d
  measure.yml      3 ok, 1 running; last Dec 18, 5:10 PM on 2b040c6c
  oracle.yml       0 ok, 7 FAILED, 1 running; last Dec 19, 3:16 PM on 2b040c6c
  outreach.yml     0 ok, 36 FAILED; last Dec 19, 2:26 PM on 2b040c6c
  quick.yml        29 ok, 4 FAILED; last Dec 19, 3:16 PM on 2b040c6c
  quickscore.yml   25 ok; last Dec 19, 3:32 PM on 2b040c6c
  storage.yml      1 ok; last Dec 19, 5:17 AM on 704c183f
  sweep.yml        23 ok, 6 FAILED; last Dec 19, 3:41 PM on 2b040c6c
  tailor.yml       3 ok, 1 FAILED, 1 running; last Dec 18, 6:50 PM on 29bbfffa
  usajobs.yml      1 ok; last Dec 18, 9:23 PM on 704c183f
  watch.yml        45 ok, 14 FAILED, 1 running; last Dec 19, 3:40 PM on 2b040c6c

== 1797628217773-oracle.yml (Dec 18, 4:10 PM, failure)
      ok employer-cbb21 — 26 read, 0 wanted, nearby and fresh
      ok employer-05064 — 1 read, 0 wanted, nearby and fresh
      ok employer-63511 — 5 read, 0 wanted, nearby and fresh
      ok employer-1d524 — 10 read, 0 wanted, nearby and fresh
      ?  employer-1ee41 ([oracle 27857]) — nothing read
      ?  employer-896a9 ([oracle be153]) — nothing read
      ok employer-534f2 — 68 read, 0 wanted, nearby and fresh
      ?  employer-bb103 ([oracle 42c34]) — nothing read
      ok employer-5f23d — 33 read, 0 wanted, nearby and fresh
      ?  employer-e0bb0 ([oracle da62a]) — nothing read
      ok employer-dc670 — 3 read, 0 wanted, nearby and fresh
      ok employer-0a1f1 — 85 read, 0 wanted, nearby and fresh
  oracle / Read Oracle portals: stopped at its time limit
  oracle: failed
  run 1797628217773 ended: failure

== 1797628239504-outreach.yml (Dec 18, 4:10 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797629772202-icims.yml (Dec 18, 4:36 PM, failure)
      ?  employer-015cf ([icims 9a76d]) — no postings read; its own site: fetch failed
      ?  employer-18adc ([icims f5092]) — no postings read; its own site: fetch failed
      ?  employer-c8f3b ([icims 011f3]) — no postings read; its own site: fetch failed
      ?  employer-3ab6b ([icims 557b8]) — no postings read; its own site: fetch failed
      ?  employer-45bee ([icims df153]) — no postings read; its own site: fetch failed
      ?  employer-d316e ([icims [postcode]]) — no postings read; its own site: fetch failed
      ?  employer-9b4e9 ([icims d5124]) — no postings read; its own site: fetch failed
      ?  employer-39b66 ([icims 87216]) — no postings read; its own site: fetch failed

== 1797629789692-outreach.yml (Dec 18, 4:36 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797631192964-watch.yml (Dec 18, 4:59 PM, failure)
    questions.yml: last ran 368 min ago, queued/-, attempt 1 -> running now
    date: invalid date ‘null’
    /var/lib/applynow/tmp/1797631192964-watch-0/runner/step-1963110-1797631207746-jx5ad2zhy0f.sh: line 178: 1797631261 -  : syntax error: operand expected (error token is "-  ")
    started: 2; started again: 1
    mail: the turn comes round in 104 s
    mail: the panel answered 200 {"ok":true,"mail":"done","watch":"GitHub answered 403","holds":"in line: held 0, released 0, failed 0","pool":"nothing to change","scored_for":4,"counts":{"read":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"6 of 6","health":"1 to look at","calls":"off"}
    mail: turn taken
    backup clock: NOT WORKING (the panel cannot wake the clock; GitHub's own timer is the only way back in)
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: the sweep has its own run (in_progress, begun 3 min ago); nothing is read from here
    waiting 1295 s, then starting the next run
    /var/lib/applynow/tmp/1797631192964-watch-0/runner/step-1963110-1797631410851-b5oqp3w3dg.sh: line 181: 1970167 Killed                  sleep "$left"
  watch: failed
  run 1797631192964 ended: failure

== 1797631259052-outreach.yml (Dec 18, 5:00 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797631798165-tailor.yml (Dec 18, 5:09 PM, failure)
    ==== person 6 of 6 ====
    the résumé on file still has 3 template blank(s); written from without them
    Workday jobs the scorer had only a title for: 120; postings read: 59; sent back to be scored with the posting in hand: 59
    60 queued job(s) without a resume of their own (13 in the fast lane, first); writing up to 30, 8s apart; the list of roles in settings is in use.
    [answers] the machine's model is left for the browsers: load 25.7 is at or over 16.0 (8 processors x 2); the hosted models answer (said once a run).
    [answers] groq is answering.
    [answers] groq: 2 model(s) at their free limit; openai/gpt-oss-20b answered.
      ok employer-c8775 — the model was asked (essential requirements in the top third 8/21; the model's page shows fewer essential requirements); the in-house page kept
    result: {"tried":30,"written":0,"postingsRead":0,"noPosting":1,"refused":0,"failed":0,"inHouse":29,"modelAsked":1,"keptInHouse":1}
    database use (this process): 72 request(s) (GET 12, PATCH 60), 319 row(s) answered, 812 KB answered, 394 KB sent, 0 sign-in(s), 0 refresh(es)
    
    6 people's rounds done; 0 ended in an error.
    database this round: 268 call(s), p50 96 ms, p95 961 ms, slow 3, 5xx 0, timeouts 0, no answer 0, refused while the breaker was open 0; rows read 969 (paced 0 s for the read budget), most in flight at once 2; writes that could not be persisted 0; slow or failed, by what was asked: PATCH jobs 2 (lon
  tailor (1): done
  run 1797631798165 ended: failure

== 1797632744979-outreach.yml (Dec 18, 5:25 PM, failure)
  the machine's settings given to every step: LEVEL_GATE, REOFFER_SCOPE, LOCAL_AI_MODEL_PICK, LOCAL_AI_MODEL_PROSE, STANDALONE_REFILL, RUNNER_BROWSERS
  outreach / actions/checkout@v4: actions/checkout: nothing to do here (the machine keeps its code and tools)
  outreach / actions/setup-node@v4: actions/setup-node: nothing to do here (the machine keeps its code and tools)
  outreach / Install Playwright + Chromium
  outreach / Unit checks
    FAIL  usajobs: a search answer as postings
          got  [["Supply Technician","Example Agency","[…], [state]",40.2,"$45000 - $58000 per year","2026-11-19","Keep the stock.","[site e8ff6]"]]
          want [["Supply Technician","Example Agency","[…], [state]",40.2,"$45000 - $58000 per year","2026-11-20","Keep the stock.","[site e8ff6]"]]
    [answers] every free model is at its limit; nothing more is asked of them for 5 min, and questions that need one are left for later.
    FAIL  discover: a JobPosting page, normalised: place, type, pay, qualifications, date, its own number
          got  ["Store Manager","Alpha Hardware","[a place]",["[a place]"],["full_time"],"$62,000 - $74,000 per year","Three years of retail mana","2026-11-26","2026-12-25",["10421"],true]
          want ["Store Manager","Alpha Hardware","[a place]",["[a place]"],["full_time"],"$62,000 - $74,000 per year","Three years of retail mana","2026-11-26","2026-12-26",["10421"],true]

== 1797634270458-quick.yml (Dec 18, 5:51 PM, failure)
    quick, employers by interval: {"2h":6711,"1h":235,"0h":1386,"8h":2}
      person 3 of 6: kept 18, saved 13; no longer on their board, closed 2
      person 4 of 6: kept 18, saved 16; no longer on their board, closed 0
      person 5 of 6: kept 27, saved 21; no longer on their board, closed 11
      person 6 of 6: kept 26, saved 21; no longer on their board, closed 5
    quick: titles wanted only under another spelling (abbreviation, acronym, synonym): 37; set aside only by an exclusion's other spelling: 0
    quick: what was saved is handed on to be measured and scored now.
    quick: state kept for the next run (3034 KB, sealed).
    quick: this run's counts recorded.
    save gate: set aside before saving 9 posting(s) outside the United employer-82027, 9 of an employment type not chosen; 71 saved through it
  quick / Keep what this run knew for the next (sealed): kept 1 path(s) for the next run
  quick / Let go of older ones
    older kept states let go
  quick: failed
  run 1797634270458 ended: failure

== 1797634323921-outreach.yml (Dec 18, 5:52 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797636047205-discover.yml (Dec 18, 6:20 PM, failure)
      employer_site: {"sources":25,"listed":3846,"listed_out":2868,"fetched":87,"postings":85,"eligible":7,"out":{"title not wanted":2250,"unchanged for longer than the window":446,"already held, not fetched":5,"older than the window":40,"too far":190,"another state":1,"abroad":3,"remote not wanted":5
      employer_site: {"sources":74,"listed":13504,"listed_out":12631,"fetched":111,"postings":82,"eligible":10,"out":{"unchanged for longer than the window":305,"title not wanted":12055,"already held, not fetched":12,"too far":282,"older than the window":34,"employment type not chosen":10,"another sta
      employer_site: {"sources":113,"listed":6039,"listed_out":5221,"fetched":119,"postings":65,"eligible":8,"out":{"title not wanted":4683,"unchanged for longer than the window":336,"unchanged since read":38,"already held, not fetched":2,"too far":181,"older than the window":19,"another state":1,"emp
      employer_site: {"sources":98,"listed":11927,"listed_out":11482,"fetched":107,"postings":41,"eligible":1,"out":{"title not wanted":8770,"unchanged for longer than the window":2556,"unchanged since read":47,"too far":123,"abroad":6,"another state":1,"older than the window":17,"employment type not 
      employer_site: {"sources":114,"listed":4353,"listed_out":4006,"fetched":108,"postings":44,"eligible":4,"out":{"title not wanted":3748,"unchanged for longer than the window":33,"too far":218,"already held, not fetched":9,"older than the window":37,"abroad":7,"another state":1,"no place":1,"employ

== 1797637357147-sweep.yml (Dec 18, 6:42 PM, failure)
    ==== person 3 ====
    {"round":5,"ms":12397,"found":160,"kept":40,"inserted":2,"filtered":94,"why":{"title not relevant to targets":65,"posted more than 30 days ago":9,"excluded title":9,"no-go pattern":1,"outside the US":10},"errors":41,"employers":214,"not_read_yet":6883,"employers_read":173,"slice":{"systems":["gree
    {"round":1,"ms":15674,"found":1733,"kept":44,"inserted":4,"filtered":1354,"why":{"title not relevant to targets":1085,"excluded title":71,"posted more than 30 days ago":133,"no-go pattern":5,"outside the US":32,"wrong state":20,"over 40 mi":8},"errors":16,"employers":214,"not_read_yet":6220,"emplo
    {"round":6,"ms":14569,"found":367,"kept":43,"inserted":4,"filtered":283,"why":{"posted more than 30 days ago":45,"excluded title":13,"title not relevant to targets":191,"no-go pattern":1,"over 40 mi":1,"outside the US":14,"wrong state":18},"errors":36,"employers":214,"not_read_yet":6864,"employers
    requests that succeeded: 6, failed: 0
  sweep (1): done
    {"round":2,"ms":9000,"found":318,"kept":39,"inserted":11,"filtered":242,"why":{"title not relevant to targets":182,"excluded title":17,"posted more than 30 days ago":22,"no-go pattern":1,"wrong state":4,"over 40 mi":2,"outside the US":14},"errors":32,"employers":214,"not_read_yet":6205,"employers_
    /var/lib/applynow/tmp/1797637357147-sweep-100006/runner/step-2147577-1797638046974-3dxymut2m4c.sh: line 23: 2165953 Killed                  node "${GITHUB_WORKSPACE}/quiet.mjs" 2> /dev/null
    (an answer that could not be made safe to print)
  sweep (2): failed
  handon / actions/checkout@v4: actions/checkout: nothing to do here (the machine keeps its code and tools)
  handon / Hand on to measuring
    dispatch guard: measure.yml not checked (GitHub answered 401); starting it
  handon: done
  run 1797637357147 ended: failure

== 1797637361207-quick.yml (Dec 18, 6:42 PM, failure)
      person 5 of 6: kept 13, saved 11; no longer on their board, closed 5
      person 6 of 6: kept 13, saved 13 (2 from boards new to the catalogue); no longer on their board, closed 6
    quick: titles wanted only under another spelling (abbreviation, acronym, synonym): 34; set aside only by an exclusion's other spelling: 0
    quick: what was saved is handed on to be measured and scored now.
    quick: state kept for the next run (3038 KB, sealed).
    quick: this run's counts recorded.
    save gate: set aside before saving 0 posting(s) outside the United employer-82027, 2 of an employment type not chosen; 44 saved through it
  quick / Keep what this run knew for the next (sealed): kept 1 path(s) for the next run
  quick / Let go of older ones
    older kept states let go
  quick / Score what was just saved
    dispatch guard: quickscore.yml not checked (GitHub answered 401); starting it
  quick / Hand on to measuring
    dispatch guard: measure.yml not checked (GitHub answered 401); starting it
  quick: done

== 1797637402804-outreach.yml (Dec 18, 6:43 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797640378217-oracle.yml (Dec 18, 7:32 PM, failure)
      ok employer-4a764 — 1 read, 0 wanted, nearby and fresh
      ok employer-cbb21 — 3 read, 0 wanted, nearby and fresh
      ok employer-05064 — 1 read, 0 wanted, nearby and fresh
      ok employer-63511 — 4 read, 0 wanted, nearby and fresh
      ?  employer-1d524 ([oracle 40e5e]) — nothing read
      ?  employer-1ee41 ([oracle 27857]) — nothing read
      ?  employer-896a9 ([oracle be153]) — nothing read
      ok employer-534f2 — 64 read, 0 wanted, nearby and fresh
      ?  employer-bb103 ([oracle 42c34]) — nothing read
      ?  employer-5f23d ([oracle c7516]) — nothing read
      ?  employer-e0bb0 ([oracle da62a]) — nothing read
      ?  employer-dc670 ([oracle 1a4b3]) — nothing read
  oracle / Read Oracle portals: stopped at its time limit
  oracle: failed
  run 1797640378217 ended: failure

== 1797640381584-discover.yml (Dec 18, 7:33 PM, success)
      employer_site: {"sources":90,"listed":1063,"listed_out":771,"fetched":73,"postings":14,"out":{"title not wanted":499,"abroad":4,"unchanged for longer than the window":251,"too far":16,"older than the window":12,"another state":2,"remote not wanted":1},"errors":29,"forbidden":16,"crashed":18,"add
      employer_site: {"sources":113,"listed":4071,"listed_out":3630,"fetched":101,"postings":36,"eligible":5,"out":{"title not wanted":3089,"unchanged for longer than the window":261,"unchanged since read":28,"too far":262,"already held, not fetched":2,"abroad":6,"older than the window":13,"no place":
      employer_site: {"sources":119,"listed":1083,"listed_out":832,"fetched":77,"postings":14,"eligible":1,"out":{"title not wanted":560,"abroad":4,"unchanged for longer than the window":250,"too far":17,"older than the window":13,"another state":1},"qualified":1,"saved":1,"errors":29,"forbidden":16,"
      employer_site: {"sources":111,"listed":1079,"listed_out":899,"fetched":72,"postings":15,"out":{"title not wanted":746,"abroad":6,"already held, not fetched":1,"unchanged for longer than the window":131,"too far":17,"another state":1,"older than the window":13},"errors":29,"forbidden":16,"crashed
      employer_site: {"sources":118,"listed":1078,"listed_out":958,"fetched":61,"postings":8,"out":{"title not wanted":942,"abroad":7,"already held, not fetched":1,"unchanged for longer than the window":5,"too far":4,"older than the window":8},"errors":30,"forbidden":17,"crashed":18,"counted_before":8
      employer_site: {"sources":110,"listed":1083,"listed_out":877,"fetched":70,"postings":10,"eligible":1,"out":{"title not wanted":847,"abroad":7,"unchanged for longer than the window":9,"too far":9,"older than the window":14},"qualified":1,"saved":1,"errors":29,"forbidden":16,"crashed":18,"addition

== 1797640404250-outreach.yml (Dec 18, 7:33 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797641919350-outreach.yml (Dec 18, 7:58 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797643372440-watch.yml (Dec 18, 8:22 PM, failure)
    questions.yml: last ran 572 min ago, queued/-, attempt 1 -> running now
    date: invalid date ‘null’
    /var/lib/applynow/tmp/1797643372440-watch-0/runner/step-2319014-1797643407452-6aymb0z1d9e.sh: line 178: 1797643476 -  : syntax error: operand expected (error token is "-  ")
    started: 2; started again: 0
    mail: the panel answered 200 {"ok":true,"mail":"done","watch":"GitHub answered 403","holds":"in line: held 0, released 0, failed 0","pool":"nothing to change","counts":{"read":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"6 of 6","health":"1 to look at","calls":"off"}
    mail: turn taken
    backup clock: NOT WORKING (the panel cannot wake the clock; GitHub's own timer is the only way back in)
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: 14 request(s) to the panel for 6 people; done for now (nothing unread within the day, or three requests failed): 6
    scoring: 10 request(s); postings checked for fit: 70
    waiting 1218 s, then starting the next run
    /var/lib/applynow/tmp/1797643372440-watch-0/runner/step-2319014-1797643512544-efih85kf4oj.sh: line 181: 2329160 Killed                  sleep "$left"
  watch: failed
  run 1797643372440 ended: failure

== 1797645411124-watch.yml (Dec 18, 8:56 PM, failure)
    swap: nothing to do (the service runs the newest code)
  watch / Look at every job, then hand on
    started by the run before it; this run is the clock.
    database health: up: the database answered in 387 ms; data API 200 in 387 ms, sign-in service 200 in 195 ms (2 request(s))
    breaker: closed: the database answers (the database answered in 387 ms) (state read from the run before)
    health.yml: last ran 607 min ago, queued/-, attempt 1 -> running now
    assess.yml: last ran 607 min ago, queued/-, attempt 1 -> running now
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: 14 request(s) to the panel for 6 people; done for now (nothing unread within the day, or three requests failed): 6
    scoring: 10 request(s); postings checked for fit: 240
    waiting 1343 s, then starting the next run
    handed on: the next run is started
  watch: failed
  run 1797645411124 ended: failure

== 1797646924981-watch.yml (Dec 18, 9:22 PM, failure)
    outreach.yml: last ran 84 min ago, completed/failure, attempt 1 -> failed; started again
    summary.yml: not its hour
    storage.yml: not its hour
    mail.yml: last ran 569 min ago, queued/-, attempt 1 -> running now
    questions.yml: last ran 631 min ago, queued/-, attempt 1 -> running now
    date: invalid date ‘null’
    /var/lib/applynow/tmp/1797646924981-watch-0/runner/step-2416188-1797646979430-gf1xtue93je.sh: line 178: 1797647025 -  : syntax error: operand expected (error token is "-  ")
    started: 7; started again: 1
    mail: the panel answered 200 {"ok":true,"mail":"done","watch":"GitHub answered 403","holds":"in line: held 0, released 0, failed 0","pool":"nothing to change","scored_for":1,"counts":{"read":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"6 of 6","health":"1 to look at","calls":"off"}
    mail: turn taken
    backup clock: NOT WORKING (the panel cannot wake the clock; GitHub's own timer is the only way back in)
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: the sweep has its own run (in_progress, begun 2 min ago); nothing is read from here
    waiting 1326 s, then starting the next run

== 1797647016363-boards.yml (Dec 18, 9:23 PM, success)
      ?  employer-cd2d1 (bamboohr) — list not read: fetch failed

== 1797647024114-outreach.yml (Dec 18, 9:23 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797650676303-outreach.yml (Dec 18, 10:24 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797652147134-oracle.yml (Dec 18, 10:49 PM, failure)
      ok employer-e4022 — 1 read, 0 wanted, nearby and fresh
      ?  employer-77a16 ([oracle 41ff2]) — nothing read
      ?  employer-7327e ([oracle 32b26]) — nothing read
      ?  employer-4a764 ([oracle 744c2]) — nothing read
      sample from employer-cbb21: {"Id":"text of 5","Title":"text of 44","PostedDate":"text of 10","PrimaryLocation":"text of 27","keys":["Id","Title","PostedDate","PostingEndDate","Language","PrimaryLocationCountry","[…]Id","HotJobFlag","WorkplaceTypeCode","JobFamily","JobFunction","WorkerType","Cont
      ok employer-cbb21 — 4 read, 0 wanted, nearby and fresh
      ?  employer-05064 ([oracle 33dd1]) — nothing read
      ?  employer-63511 ([oracle 9bb8c]) — nothing read
      ?  employer-1d524 ([oracle 40e5e]) — nothing read
      ?  employer-1ee41 ([oracle 27857]) — nothing read
      ?  employer-896a9 ([oracle be153]) — nothing read
      ok employer-534f2 — 32 read, 0 wanted, nearby and fresh
  oracle / Read Oracle portals: stopped at its time limit
  oracle: failed
  run 1797652147134 ended: failure

== 1797652164329-outreach.yml (Dec 18, 10:49 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797653637718-watch.yml (Dec 18, 11:13 PM, failure)
    mail.yml: last ran 681 min ago, queued/-, attempt 1 -> running now
    questions.yml: last ran 743 min ago, queued/-, attempt 1 -> running now
    date: invalid date ‘null’
    /var/lib/applynow/tmp/1797653637718-watch-0/runner/step-2608959-1797653676886-rpu7fogzjx.sh: line 178: 1797653722 -  : syntax error: operand expected (error token is "-  ")
    started: 3; started again: 0
    mail: the turn comes round in 48 s
    mail: the panel answered 200 {"ok":true,"mail":"done","watch":"GitHub answered 403","holds":"in line: held 0, released 0, failed 0","pool":"nothing to change","scored_for":5,"counts":{"read":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"6 of 6","health":"1 to look at","calls":"off"}
    mail: turn unknown
    backup clock: NOT WORKING (the panel cannot wake the clock; GitHub's own timer is the only way back in)
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: the sweep has its own run (in_progress, begun 3 min ago); nothing is read from here
    waiting 1266 s, then starting the next run
  watch: failed
  run 1797653637718 ended: failure

== 1797653691140-sweep.yml (Dec 18, 11:14 PM, failure)
    {"round":4,"ms":13374,"found":273,"kept":45,"inserted":3,"filtered":187,"why":{"title not relevant to targets":123,"posted more than 30 days ago":26,"excluded title":18,"no-go pattern":1,"outside the US":15,"over 40 mi":1,"wrong state":3},"errors":30,"employers":219,"not_read_yet":7205,"employers_
    {"round":4,"ms":10168,"found":473,"kept":32,"inserted":0,"filtered":396,"why":{"title not relevant to targets":235,"posted more than 30 days ago":83,"excluded title":39,"no-go pattern":1,"over 40 mi":6,"outside the US":20,"location unknown":1,"wrong state":11},"errors":27,"employers":219,"not_read
    {"round":5,"ms":11852,"found":275,"kept":46,"inserted":5,"filtered":203,"why":{"title not relevant to targets":121,"excluded title":36,"posted more than 30 days ago":23,"no-go pattern":1,"outside the US":19,"wrong state":1,"over 40 mi":2},"errors":31,"employers":219,"not_read_yet":7188,"employers_
    {"round":5,"ms":8701,"found":469,"kept":40,"inserted":3,"filtered":359,"why":{"title not relevant to targets":230,"excluded title":21,"posted more than 30 days ago":76,"no-go pattern":2,"outside the US":18,"wrong state":11,"over 40 mi":1},"errors":25,"employers":219,"not_read_yet":6519,"employers_
    {"round":6,"ms":14650,"found":199,"kept":47,"inserted":6,"filtered":126,"why":{"title not relevant to targets":85,"posted more than 30 days ago":17,"excluded title":11,"no-go pattern":1,"outside the US":12},"errors":34,"employers":219,"not_read_yet":7175,"employers_read":185,"slice":{"systems":["g
    requests that succeeded: 6, failed: 0
  sweep (1): done
    {"round":6,"ms":9067,"found":351,"kept":33,"inserted":2,"filtered":273,"why":{"posted more than 30 days ago":72,"title not relevant to targets":149,"excluded title":25,"no-go pattern":1,"outside the US":14,"wrong state":11,"over 40 mi":1},"errors":27,"employers":219,"not_read_yet":6501,"employers_
    requests that succeeded: 6, failed: 0
  sweep (2): done
  handon / actions/checkout@v4: actions/checkout: nothing to do here (the machine keeps its code and tools)
  handon / Hand on to measuring
    dispatch guard: measure.yml not checked (GitHub answered 401); starting it
  handon: done
  run 1797653691140 ended: failure

== 1797655184064-watch.yml (Dec 18, 11:39 PM, failure)
  the machine's settings given to every step: LEVEL_GATE, REOFFER_SCOPE, LOCAL_AI_MODEL_PICK, LOCAL_AI_MODEL_PROSE, STANDALONE_REFILL, RUNNER_BROWSERS
  watch / actions/checkout@v4: actions/checkout: nothing to do here (the machine keeps its code and tools)
  watch / The service on the newest code
    swap: nothing to do (the service runs the newest code)
  watch / Look at every job, then hand on
    no clock was running; this run becomes it.
    database health: up: the database answered in 118 ms; data API 200 in 118 ms, sign-in service 200 in 126 ms (2 request(s))
    breaker: closed: the database answers (the database answered in 118 ms) (state read from nothing (closed))
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: 14 request(s) to the panel for 6 people; done for now (nothing unread within the day, or three requests failed): 6
    scoring: 10 request(s); postings checked for fit: 149
    waiting 1354 s, then starting the next run
  watch: failed
  run 1797655184064 ended: failure

== 1797656761130-outreach.yml (Dec 19, 12:06 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797658240931-outreach.yml (Dec 19, 12:30 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797659748754-outreach.yml (Dec 19, 12:55 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797660363909-quick.yml (Dec 19, 1:06 AM, failure)
    quick: someone is catching up: up to 4000 request(s) this run, 3400 of them for catching up
    person 3 of 6: still catching up: 675 board(s) to read for them next run.
    person 4 of 6: still catching up: 612 board(s) to read for them next run.
    person 5 of 6: still catching up: 612 board(s) to read for them next run.
    person 6 of 6: still catching up: 652 board(s) to read for them next run.
    quick: {"people":4,"employers":8555,"due":748,"read":579,"deferred":700,"requests":96,"conditional":0,"not_modified":0,"limited":55,"refused":0,"errors":0,"hosts_left":0,"max_per_host":1,"kb":906,"kept":41,"saved":41,"cold":false} in 947s
    quick, by system: {"workday":{"employers":48,"requests":96,"conditional":0,"not_modified":0,"limited":55,"errors":0,"refused":0,"new":177,"relevant":13,"saved":41,"cold":22}}
    quick, slow-down answers: {"429":55,"503":0,"retry_after":0,"group_cools":5,"group_cool_ms":19620,"group_waits":95,"group_waited_ms":860348}; a system waited for as a whole (up to 10000 ms a time)
    quick, employers by interval: {"2h":6865,"1h":254,"0h":1387,"4h":47,"16h":2}
      person 3 of 6: kept 12, saved 12 (10 from boards new to the catalogue); no longer on their board, closed 0
      person 4 of 6: kept 6, saved 6 (4 from boards new to the catalogue); no longer on their board, closed 0
      person 5 of 6: kept 11, saved 11 (9 from boards new to the catalogue); no longer on their board, closed 0
      person 6 of 6: kept 12, saved 12 (10 from boards new to the catalogue); no longer on their board, closed 0
    quick: not read (Cannot find module '/var/lib/applynow/w/1797660363909/titlesyn.mjs' […] from /var/lib/applynow/)
  quick: a leg could not be run (ENOENT: no such file or directory, open '/var/lib/applynow/tmp/1797660363909-qui)

== 1797661285188-outreach.yml (Dec 19, 1:21 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797662800652-discover.yml (Dec 19, 1:46 AM, success)
      employer_site: {"sources":71,"listed":64372,"listed_out":53410,"fetched":101,"postings":79,"eligible":10,"out":{"too far":924,"title not wanted":11326,"unchanged for longer than the window":41034,"unchanged since read":30,"abroad":137,"older than the window":28},"merged":1,"held":1,"qualified":8
      employer_site: {"sources":54,"listed":32693,"listed_out":28580,"fetched":97,"postings":50,"eligible":7,"out":{"title not wanted":24089,"unchanged for longer than the window":3638,"already held, not fetched":13,"older than the window":21,"too far":736,"abroad":113,"unchanged since read":20,"emplo
      employer_site: {"sources":132,"listed":25167,"listed_out":21450,"fetched":124,"postings":42,"eligible":3,"out":{"title not wanted":19536,"unchanged for longer than the window":1214,"too far":610,"already held, not fetched":9,"older than the window":39,"abroad":66,"unchanged since read":20,"anoth
      employer_site: {"sources":130,"listed":32483,"listed_out":27114,"fetched":140,"postings":65,"eligible":11,"out":{"unchanged for longer than the window":1392,"title not wanted":24662,"already held, not fetched":12,"too far":949,"older than the window":46,"abroad":112,"employment type not chosen":
      employer_site: {"sources":127,"listed":24961,"listed_out":19106,"fetched":117,"postings":43,"eligible":7,"out":{"title not wanted":16617,"abroad":112,"unchanged for longer than the window":1451,"too far":915,"already held, not fetched":12,"older than the window":42,"employment type not chosen":2
      employer_site: {"sources":138,"listed":22187,"listed_out":16057,"fetched":110,"postings":31,"eligible":4,"out":{"title not wanted":13735,"already held, not fetched":1,"abroad":129,"unchanged since read":20,"unchanged for longer than the window":1500,"too far":680,"older than the window":17,"anot

== 1797662809245-outreach.yml (Dec 19, 1:46 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797664308623-oracle.yml (Dec 19, 2:11 AM, failure)
      ok employer-b8781 — 13 read, 0 wanted, nearby and fresh
      ok employer-924dd — 38 read, 0 wanted, nearby and fresh
      ok employer-7a598 — 20 read, 0 wanted, nearby and fresh
      ?  employer-fd5af ([oracle e1739]) — nothing read
      ok employer-0e0fe — 1 read, 0 wanted, nearby and fresh
      ?  employer-98b89 ([oracle fa6c7]) — nothing read
      ok employer-3c08c — 20 read, 0 wanted, nearby and fresh
      ok employer-713d2 — 74 read, 0 wanted, nearby and fresh
      ok employer-0a1f1 — 74 read, 0 wanted, nearby and fresh
      ok employer-a9e86 — 8 read, 0 wanted, nearby and fresh
      ?  employer-d807f ([oracle 24f8c]) — nothing read
      ok employer-4a211 — 34 read, 0 wanted, nearby and fresh
  oracle / Read Oracle portals: stopped at its time limit
  oracle: failed
  run 1797664308623 ended: failure

== 1797665808426-outreach.yml (Dec 19, 2:36 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797667327885-outreach.yml (Dec 19, 3:02 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797668829480-sweep.yml (Dec 19, 3:27 AM, failure)
    Running: discover
    ==== person 4 ====
    {"round":1,"ms":13645,"found":747,"kept":26,"inserted":2,"filtered":596,"why":{"excluded title":27,"title not relevant to targets":535,"posted more than 30 days ago":25,"outside the US":8,"wrong state":1},"errors":25,"employers":219,"not_read_yet":6822,"employers_read":194,"slice":{"systems":["gre
    {"round":2,"ms":14429,"found":291,"kept":16,"inserted":1,"filtered":249,"why":{"excluded title":25,"title not relevant to targets":204,"posted more than 30 days ago":12,"outside the US":7,"over 40 mi":1},"errors":31,"employers":219,"not_read_yet":6807,"employers_read":188,"slice":{"systems":["gree
    {"round":3,"ms":21746,"found":303,"kept":18,"inserted":0,"filtered":250,"why":{"title not relevant to targets":210,"posted more than 30 days ago":11,"excluded title":22,"over 40 mi":1,"outside the US":6},"errors":27,"employers":219,"not_read_yet":6790,"employers_read":192,"slice":{"systems":["gree
    {"round":4,"ms":14358,"found":295,"kept":22,"inserted":2,"filtered":238,"why":{"title not relevant to targets":194,"posted more than 30 days ago":17,"excluded title":20,"outside the US":7},"errors":28,"employers":219,"not_read_yet":6775,"employers_read":191,"slice":{"systems":["greenhouse","lever"
    {"round":5,"ms":10490,"found":293,"kept":16,"inserted":0,"filtered":243,"why":{"title not relevant to targets":195,"excluded title":18,"posted more than 30 days ago":21,"outside the US":8,"wrong state":1},"errors":29,"employers":219,"not_read_yet":6759,"employers_read":190,"slice":{"systems":["gre
    {"round":6,"ms":10943,"found":281,"kept":17,"inserted":1,"filtered":230,"why":{"title not relevant to targets":196,"posted more than 30 days ago":14,"excluded title":15,"outside the US":5},"errors":29,"employers":219,"not_read_yet":6743,"employers_read":190,"slice":{"systems":["greenhouse","lever"
    requests that succeeded: 6, failed: 0
  sweep (3): done
  handon / actions/checkout@v4: actions/checkout: nothing to do here (the machine keeps its code and tools)
  handon / Hand on to measuring
    dispatch guard: measure.yml not checked (GitHub answered 401); starting it
  handon: done
  run 1797668829480 ended: failure

== 1797668848383-outreach.yml (Dec 19, 3:27 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797670324146-watch.yml (Dec 19, 3:52 AM, failure)
    mail: the panel answered 200 {"ok":true,"mail":"done","watch":"GitHub answered 403","holds":"in line: held 0, released 0, failed 0","pool":"nothing to change","scored_for":5,"counts":{"read":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"2 of 6","health":"1 to look at","calls":"off"}
    mail: turn taken
    backup clock: NOT WORKING (the panel cannot wake the clock; GitHub's own timer is the only way back in)
    mail, group 1 of 6, round 1: the panel answered 200 {"ok":true,"mail":"done","watch":"not due","people":"1 of 1","group":"1 of 6"}
    mail, group 2 of 6, round 1: the panel answered 200 {"ok":true,"mail":"done","watch":"not due","counts":{"read":22,"stored":19,"drafted":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"1 of 1","group":"2 of 6"}
    mail, group 3 of 6, round 1: the panel answered 200 {"ok":true,"mail":"done","watch":"not due","counts":{"read":14,"stored":13,"drafted":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"1 of 1","group":"3 of 6"}
    mail, group 4 of 6, round 1: the panel answered 200 {"ok":true,"mail":"done","watch":"not due","counts":{"read":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"1 of 1","group":"4 of 6"}
    mail, group 5 of 6, round 1: the panel answered 200 {"ok":true,"mail":"done","watch":"not due","people":"1 of 1","group":"5 of 6"}
    mail, group 6 of 6, round 1: the panel answered 200 {"ok":true,"mail":"done","watch":"not due","people":"1 of 1","group":"6 of 6"}
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: the sweep has its own run (in_progress, begun 3 min ago); nothing is read from here
    waiting 1249 s, then starting the next run
  watch: failed
  run 1797670324146 ended: failure

== 1797670423248-sweep.yml (Dec 19, 3:53 AM, failure)
    ==== person 3 ====
  sweep (0): failed
    {"round":1,"ms":9161,"found":372,"kept":30,"inserted":1,"filtered":297,"why":{"posted more than 30 days ago":66,"excluded title":26,"title not relevant to targets":166,"no-go pattern":1,"over 40 mi":11,"outside the US":16,"wrong state":11},"errors":27,"employers":219,"not_read_yet":6373,"employers
    {"round":2,"ms":9461,"found":720,"kept":35,"inserted":3,"filtered":648,"why":{"title not relevant to targets":432,"posted more than 30 days ago":74,"excluded title":99,"no-go pattern":4,"outside the US":14,"over 40 mi":8,"wrong state":16,"location unknown":1},"errors":29,"employers":219,"not_read_
    {"round":3,"ms":7626,"found":270,"kept":29,"inserted":0,"filtered":204,"why":{"title not relevant to targets":151,"excluded title":16,"posted more than 30 days ago":17,"no-go pattern":8,"outside the US":11,"wrong state":1},"errors":29,"employers":219,"not_read_yet":6341,"employers_read":190,"slice
    {"round":4,"ms":8476,"found":349,"kept":31,"inserted":0,"filtered":273,"why":{"posted more than 30 days ago":60,"title not relevant to targets":152,"excluded title":32,"no-go pattern":1,"location unknown":1,"outside the US":14,"over 40 mi":2,"wrong state":11},"errors":29,"employers":219,"not_read_
    {"round":5,"ms":8551,"found":342,"kept":32,"inserted":0,"filtered":265,"why":{"title not relevant to targets":152,"excluded title":25,"posted more than 30 days ago":61,"no-go pattern":1,"wrong state":13,"outside the US":12,"over 40 mi":1},"errors":27,"employers":219,"not_read_yet":6309,"employers_
    {"round":6,"ms":8252,"found":226,"kept":30,"inserted":2,"filtered":170,"why":{"title not relevant to targets":120,"excluded title":18,"posted more than 30 days ago":18,"no-go pattern":1,"location unknown":5,"wrong state":1,"outside the US":7},"errors":31,"employers":219,"not_read_yet":6293,"employ
    requests that succeeded: 6, failed: 0
  sweep (2): done
  handon / actions/checkout@v4: actions/checkout: nothing to do here (the machine keeps its code and tools)
  handon / Hand on to measuring
    dispatch guard: measure.yml not checked (GitHub answered 401); starting it
  handon: done
  run 1797670423248 ended: failure

== 1797670438114-outreach.yml (Dec 19, 3:53 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797672364819-outreach.yml (Dec 19, 4:26 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797673902000-outreach.yml (Dec 19, 4:51 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797675462535-oracle.yml (Dec 19, 5:17 AM, failure)
      ?  employer-de1d3 ([oracle af0cd]) — nothing read
      ?  employer-d8d4d ([oracle 10bc4]) — nothing read
      ok employer-5fe3e — 25 read, 0 wanted, nearby and fresh
      ok employer-ccf47 — 33 read, 0 wanted, nearby and fresh
      ok employer-b8781 — 25 read, 0 wanted, nearby and fresh
      ok employer-af1d2 — 5 read, 0 wanted, nearby and fresh
      ?  employer-e31c5 ([oracle e883f]) — nothing read (HTTP 503)
      ?  employer-5e0b7 ([oracle c6b54]) — nothing read (HTTP 503)
      ?  employer-b5b79 ([oracle acdd3]) — nothing read
      ok employer-900fe — 15 read, 0 wanted, nearby and fresh
      ok employer-eeaa4 — 114 read, 0 wanted, nearby and fresh
      ok employer-81a8c — 51 read, 0 wanted, nearby and fresh
  oracle / Read Oracle portals: stopped at its time limit
  oracle: failed
  run 1797675462535 ended: failure

== 1797675474645-outreach.yml (Dec 19, 5:17 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797675477206-storage.yml (Dec 19, 5:17 AM, success)
  job safeguards: skipped

== 1797676938654-outreach.yml (Dec 19, 5:42 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797678379727-watch.yml (Dec 19, 6:06 AM, failure)
    discover.yml: last ran 259 min ago, completed/success, attempt 1 -> not due
    icims.yml: last ran 810 min ago, queued/-, attempt 1 -> running now
    adp.yml: last ran 522 min ago, queued/-, attempt 1 -> running now
    ukg.yml: last ran 1017 min ago, queued/-, attempt 1 -> running now
    smartrecruiters.yml: last ran 335 min ago, queued/-, attempt 1 -> running now
    major-boards.yml: last ran 582 min ago, queued/-, attempt 1 -> running now
    usajobs.yml: last ran 522 min ago, completed/success, attempt 1 -> not due
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: 14 request(s) to the panel for 6 people; done for now (nothing unread within the day, or three requests failed): 6
    scoring: 10 request(s); postings checked for fit: 224
    waiting 1344 s, then starting the next run
    handed on: the next run is started
  watch: failed
  run 1797678379727 ended: failure

== 1797679905886-sweep.yml (Dec 19, 6:31 AM, failure)
    {"round":6,"ms":11607,"found":411,"kept":50,"inserted":4,"filtered":335,"why":{"posted more than 30 days ago":68,"title not relevant to targets":207,"excluded title":28,"no-go pattern":1,"outside the US":26,"over 40 mi":5},"errors":31,"employers":222,"not_read_yet":7036,"employers_read":191,"slice
    requests that succeeded: 6, failed: 0
  sweep (1): done
    {"round":2,"ms":11909,"found":304,"kept":17,"inserted":0,"filtered":261,"why":{"excluded title":44,"posted more than 30 days ago":14,"title not relevant to targets":190,"over 40 mi":2,"outside the US":7,"location unknown":3,"wrong state":1},"errors":31,"employers":222,"not_read_yet":6718,"employer
    {"round":3,"ms":15264,"found":1241,"kept":18,"inserted":0,"filtered":1197,"why":{"excluded title":35,"title not relevant to targets":953,"posted more than 30 days ago":105,"outside the US":5,"location unknown":1,"wrong state":67,"over 40 mi":31},"errors":31,"employers":222,"not_read_yet":6702,"emp
    {"round":4,"ms":11901,"found":310,"kept":17,"inserted":0,"filtered":267,"why":{"excluded title":56,"title not relevant to targets":192,"posted more than 30 days ago":12,"over 40 mi":1,"wrong state":1,"outside the US":5},"errors":32,"employers":222,"not_read_yet":6687,"employers_read":190,"slice":{
    {"round":5,"ms":24320,"found":2836,"kept":29,"inserted":0,"filtered":2781,"why":{"title not relevant to targets":2176,"excluded title":91,"posted more than 30 days ago":252,"no-go pattern":1,"wrong state":187,"over 40 mi":70,"outside the US":4},"errors":31,"employers":222,"not_read_yet":6670,"empl
    {"round":6,"ms":11241,"found":866,"kept":28,"inserted":0,"filtered":812,"why":{"title not relevant to targets":568,"posted more than 30 days ago":111,"excluded title":109,"wrong state":4,"outside the US":13,"over 40 mi":7},"errors":31,"employers":222,"not_read_yet":6654,"employers_read":191,"slice
    requests that succeeded: 6, failed: 0
  sweep (3): done
  handon / actions/checkout@v4: actions/checkout: nothing to do here (the machine keeps its code and tools)
  handon / Hand on to measuring
    dispatch guard: measure.yml not checked (GitHub answered 401); starting it
  handon: done
  run 1797679905886 ended: failure

== 1797679920543-outreach.yml (Dec 19, 6:32 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797681399349-watch.yml (Dec 19, 6:56 AM, failure)
    feeds.yml: last ran 573 min ago, completed/success, attempt 1 -> not due
    successfactors.yml: last ran 1016 min ago, queued/-, attempt 1 -> running now
    jobposting.yml: last ran 962 min ago, queued/-, attempt 1 -> running now
    hotread.yml: last ran 992 min ago, queued/-, attempt 1 -> running now
    discover.yml: last ran 310 min ago, completed/success, attempt 1 -> not due
    icims.yml: last ran 860 min ago, queued/-, attempt 1 -> running now
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: the sweep began its own run; nothing more is read from here
    reading: 0 request(s) to the panel for 6 people; done for now (nothing unread within the day, or three requests failed): 0
    scoring: 10 request(s); postings checked for fit: 115
    waiting 1469 s, then starting the next run
    handed on: the next run is started
  watch: failed
  run 1797681399349 ended: failure

== 1797681413727-sweep.yml (Dec 19, 6:56 AM, failure)
    requests that succeeded: 6, failed: 0
  sweep (1): done
    {"round":1,"ms":7694,"found":259,"kept":28,"inserted":0,"filtered":194,"why":{"title not relevant to targets":141,"excluded title":19,"posted more than 30 days ago":10,"no-go pattern":1,"wrong state":12,"over 40 mi":2,"outside the US":9},"errors":30,"employers":222,"not_read_yet":6334,"employers_r
    {"round":2,"ms":8340,"found":275,"kept":29,"inserted":1,"filtered":209,"why":{"title not relevant to targets":157,"posted more than 30 days ago":23,"excluded title":16,"no-go pattern":1,"outside the US":11,"wrong state":1},"errors":29,"employers":222,"not_read_yet":6317,"employers_read":193,"slice
    {"round":3,"ms":8783,"found":399,"kept":35,"inserted":0,"filtered":319,"why":{"title not relevant to targets":199,"posted more than 30 days ago":61,"excluded title":26,"no-go pattern":1,"outside the US":17,"over 40 mi":3,"wrong state":12},"errors":28,"employers":222,"not_read_yet":6302,"employers_
    {"round":4,"ms":8486,"found":296,"kept":28,"inserted":0,"filtered":231,"why":{"title not relevant to targets":167,"posted more than 30 days ago":16,"excluded title":27,"no-go pattern":1,"wrong state":5,"over 40 mi":5,"outside the US":10},"errors":29,"employers":222,"not_read_yet":6285,"employers_r
    {"round":5,"ms":8086,"found":271,"kept":31,"inserted":3,"filtered":203,"why":{"posted more than 30 days ago":18,"excluded title":21,"title not relevant to targets":146,"no-go pattern":1,"outside the US":10,"over 40 mi":4,"wrong state":3},"errors":30,"employers":222,"not_read_yet":6270,"employers_r
    {"round":6,"ms":9204,"found":314,"kept":28,"inserted":0,"filtered":249,"why":{"posted more than 30 days ago":19,"title not relevant to targets":193,"excluded title":19,"no-go pattern":1,"outside the US":13,"over 40 mi":2,"wrong state":2},"errors":29,"employers":222,"not_read_yet":6253,"employers_r
    requests that succeeded: 6, failed: 0
  sweep (2): done
  handon / actions/checkout@v4: actions/checkout: nothing to do here (the machine keeps its code and tools)
  handon / Hand on to measuring
    dispatch guard: measure.yml not checked (GitHub answered 401); starting it
  handon: done
  run 1797681413727 ended: failure

== 1797682949249-outreach.yml (Dec 19, 7:22 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797684419071-watch.yml (Dec 19, 7:46 AM, failure)
    mail.yml: last ran 201 min ago, queued/-, attempt 1 -> running now
    questions.yml: last ran 310 min ago, queued/-, attempt 1 -> running now
    date: invalid date ‘null’
    /var/lib/applynow/tmp/1797684419071-watch-0/runner/step-3609280-1797684438561-r2ewol2eo38.sh: line 178: 1797684542 -  : syntax error: operand expected (error token is "-  ")
    started: 3; started again: 0
    mail: the panel answered 200 {"ok":true,"mail":"done","watch":"GitHub answered 403","holds":"in line: held 0, released 0, failed 0","pool":"nothing to change","scored_for":4,"counts":{"read":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"6 of 6","health":"1 to look at","calls":"off"}
    mail: turn taken
    backup clock: NOT WORKING (the panel cannot wake the clock; GitHub's own timer is the only way back in)
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: 14 request(s) to the panel for 6 people; done for now (nothing unread within the day, or three requests failed): 6
    scoring: 13 request(s); postings checked for fit: 62
    waiting 1226 s, then starting the next run
  watch: failed
  run 1797684419071 ended: failure

== 1797684472875-discover.yml (Dec 19, 7:47 AM, success)
      employer_site: {"sources":64,"listed":2005,"listed_out":1737,"fetched":98,"postings":69,"eligible":5,"out":{"title not wanted":621,"too employer-a3105":181,"unchanged for longer than the window":908,"unchanged since read":70,"already held, not fetched":1,"older than the window":20,"remote not wa
      employer_site: {"sources":130,"listed":8853,"listed_out":8458,"fetched":107,"postings":33,"eligible":2,"out":{"title not wanted":5962,"abroad":5,"unchanged since read":67,"unchanged for longer than the window":2418,"too employer-a3105":18,"another state":1,"older than the window":16,"employment 
      employer_site: {"sources":141,"listed":1251,"listed_out":982,"fetched":102,"postings":26,"eligible":1,"out":{"title not wanted":901,"abroad":7,"unchanged since read":58,"unchanged for longer than the window":18,"already held, not fetched":1,"too employer-a3105":12,"older than the window":9,"no p
      employer_site: {"sources":139,"listed":11350,"listed_out":10888,"fetched":138,"postings":61,"eligible":10,"out":{"title not wanted":10565,"abroad":10,"already held, not fetched":13,"unchanged for longer than the window":27,"too employer-a3105":289,"older than the window":42,"employment type not 
      employer_site: {"sources":136,"listed":1044,"listed_out":645,"fetched":94,"postings":23,"eligible":3,"out":{"title not wanted":598,"abroad":8,"unchanged since read":28,"already held, not fetched":7,"too employer-a3105":15,"older than the window":13,"unchanged for longer than the window":1,"no pl
      employer_site: {"sources":147,"listed":1054,"listed_out":669,"fetched":99,"postings":27,"eligible":4,"out":{"title not wanted":595,"abroad":8,"unchanged since read":48,"already held, not fetched":3,"too employer-a3105":22,"older than the window":16,"another state":1,"unchanged for longer than th

== 1797686067549-outreach.yml (Dec 19, 8:14 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797687480273-oracle.yml (Dec 19, 8:38 AM, failure)
    228 employer(s) on Oracle with a known site; 74 title(s); saving postings.
      searching around home works on this feed
      sample from employer-afa80: {"Id":"text of 5","Title":"text of 24","PostedDate":"text of 10","PrimaryLocation":"text of 27","keys":["Id","Title","PostedDate","PostingEndDate","Language","PrimaryLocationCountry","[…]Id","HotJobFlag","WorkplaceTypeCode","JobFamily","JobFunction","WorkerType","Cont
      ok employer-afa80 — 8 read, 0 wanted, nearby and fresh
      ?  employer-c4358 ([oracle 35177]) — nothing read (HTTP 503)
      ?  employer-0f3b9 ([oracle e1b28]) — nothing read
      sample from employer-e4022: {"Id":"text of 7","Title":"text of 10","PostedDate":"text of 10","PrimaryLocation":"text of 31","keys":["Id","Title","PostedDate","PostingEndDate","Language","PrimaryLocationCountry","[…]Id","HotJobFlag","WorkplaceTypeCode","JobFamily","JobFunction","WorkerType","Cont
      ok employer-e4022 — 6 read, 0 wanted, nearby and fresh
      ?  employer-77a16 ([oracle 41ff2]) — nothing read
      ?  employer-7327e ([oracle 32b26]) — nothing read
      ok employer-4a764 — 1 read, 0 wanted, nearby and fresh
      ok employer-cbb21 — 46 read, 0 wanted, nearby and fresh
  oracle / Read Oracle portals: stopped at its time limit
  oracle: failed
  run 1797687480273 ended: failure

== 1797688994321-outreach.yml (Dec 19, 9:03 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797690468471-watch.yml (Dec 19, 9:27 AM, failure)
    mail.yml: last ran 302 min ago, queued/-, attempt 1 -> running now
    questions.yml: last ran 411 min ago, queued/-, attempt 1 -> running now
    date: invalid date ‘null’
    /var/lib/applynow/tmp/1797690468471-watch-0/runner/step-3807250-1797690495454-812x9166o4s.sh: line 178: 1797690610 -  : syntax error: operand expected (error token is "-  ")
    started: 6; started again: 0
    mail: the turn comes round in 54 s
    mail: the panel answered 200 {"ok":true,"mail":"done","watch":"GitHub answered 403","holds":"in line: held 0, released 0, failed 0","pool":"nothing to change","scored_for":5,"counts":{"read":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"6 of 6","health":"1 to look at","calls":"off"}
    mail: turn taken
    backup clock: NOT WORKING (the panel cannot wake the clock; GitHub's own timer is the only way back in)
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: the sweep has its own run (in_progress, begun 2 min ago); nothing is read from here
    waiting 1283 s, then starting the next run
  watch: failed
  run 1797690468471 ended: failure

== 1797690524969-quick.yml (Dec 19, 9:28 AM, failure)
    swap: nothing to do (the service runs the newest code)
  quick / The database breaker's gate
    database health: up: the database answered in 580 ms; data API 200 in 580 ms, sign-in service 200 in 213 ms (2 request(s))
    gate: quick.yml may run (breaker closed; the database answered in 580 ms)
  quick / What the last run knew (sealed): 1 of 1 checkout path(s) restored from this machine
  quick / Read what is due
    quick: state from the last run, 8563 employers known.
    person 1 of 6: autopilot is off; not read for them.
    person 2 of 6: autopilot is off; not read for them.
    person 3 of 6: catching up since 2026-11-17: 676 of 8562 board(s) still to read for them.
    person 4 of 6: catching up since 2026-11-16: 613 of 8562 board(s) still to read for them.
    person 5 of 6: catching up since 2026-11-16: 613 of 8559 board(s) still to read for them.
    person 6 of 6: catching up since 2026-11-16: 653 of 8559 board(s) still to read for them.
    quick: someone is catching up: up to 4000 request(s) this run, 3400 of them for catching up
  run 1797690524969 ended: failure

== 1797690815052-watch.yml (Dec 19, 9:33 AM, failure)
    questions.yml: last ran 416 min ago, queued/-, attempt 1 -> running now
    date: invalid date ‘null’
    /var/lib/applynow/tmp/1797690815052-watch-0/runner/step-3819920-1797690820855-f2qb1l7fm99.sh: line 178: 1797690889 -  : syntax error: operand expected (error token is "-  ")
    started: 1; started again: 0
    mail: the panel answered 200 {"ok":true,"mail":"not due","watch":"not due","holds":"in line: held 0, released 0, failed 0","pool":"nothing to change"}
    mail: turn not due
    backup clock: not its turn this time
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    mail: the turn was taken; asked again in 300 s
    mail, asked again: the panel answered 200 {"ok":true,"mail":"not due","watch":"not due","holds":"in line: held 0, released 0, failed 0","pool":"nothing to change","scored_for":6}
    mail: turn not due
    mail: the turn was taken; asked again in 300 s
  watch: failed
  run 1797690815052 ended: failure

== 1797691644917-outreach.yml (Dec 19, 9:47 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797694801819-outreach.yml (Dec 19, 10:40 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797696145460-watch.yml (Dec 19, 11:02 AM, failure)
    indexes.yml: last ran 8023 min ago, completed/success, attempt 1 -> not due
    crawl.yml: last ran 93 min ago, queued/-, attempt 1 -> running now
    nearby.yml: last ran 3691 min ago, completed/success, attempt 1 -> not due
    natcat.yml: last ran 194 min ago, queued/-, attempt 1 -> running now
    titles.yml: last ran 93 min ago, queued/-, attempt 1 -> running now
    outreach.yml: last ran 23 min ago, in_progress/-, attempt 1 -> running now
    summary.yml: not its hour
    storage.yml: not its hour
    mail.yml: last ran 396 min ago, queued/-, attempt 1 -> running now
    questions.yml: last ran 506 min ago, queued/-, attempt 1 -> running now
    date: invalid date ‘null’
    /var/lib/applynow/tmp/1797696145460-watch-0/runner/step-4000216-1797696175177-8guj3h6ikn.sh: line 178: 1797696231 -  : syntax error: operand expected (error token is "-  ")
    started: 3; started again: 0
    mail: the turn comes round in 107 s
  run 1797696145460 ended: failure

== 1797696259899-watch.yml (Dec 19, 11:04 AM, failure)
    phones.yml: last ran 0 min ago, queued/-, attempt 1 -> running now
    resolve.yml: last ran 423 min ago, queued/-, attempt 1 -> running now
    indexes.yml: last ran 8024 min ago, completed/success, attempt 1 -> not due
    crawl.yml: last ran 94 min ago, queued/-, attempt 1 -> running now
    nearby.yml: last ran 3692 min ago, completed/success, attempt 1 -> not due
    natcat.yml: last ran 196 min ago, queued/-, attempt 1 -> running now
    titles.yml: last ran 94 min ago, queued/-, attempt 1 -> running now
    outreach.yml: last ran 24 min ago, in_progress/-, attempt 1 -> running now
    summary.yml: not its hour
    storage.yml: not its hour
    mail.yml: last ran 398 min ago, queued/-, attempt 1 -> running now
    questions.yml: last ran 507 min ago, queued/-, attempt 1 -> running now
    date: invalid date ‘null’
    /var/lib/applynow/tmp/1797696259899-watch-0/runner/step-4005169-1797696264116-3i7iqhacrd9.sh: line 178: 1797696304 -  : syntax error: operand expected (error token is "-  ")
    started: 1; started again: 0

== 1797697739692-outreach.yml (Dec 19, 11:28 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797699245926-oracle.yml (Dec 19, 11:54 AM, failure)
      ?  employer-e92fc ([oracle 81651]) — nothing read
      ?  employer-a391f ([oracle f84f2]) — nothing read
      ok employer-f2113 — 1 read, 0 wanted, nearby and fresh
      ?  employer-8b43d ([oracle 590a2]) — nothing read
      ok employer-41a15 — 18 read, 0 wanted, nearby and fresh
      ?  employer-26d49 ([oracle 73a89]) — nothing read
      ?  employer-be9dc ([oracle 85d4b]) — nothing read
      ?  employer-d1128 ([oracle 442d2]) — nothing read
      ?  employer-fb420 ([oracle afeb8]) — nothing read
      ?  employer-b6f14 ([oracle 42c20]) — nothing read
      ?  employer-b4486 ([oracle 86856]) — nothing read
      ok employer-924dd — 39 read, 0 wanted, nearby and fresh
  oracle / Read Oracle portals: stopped at its time limit
  oracle: failed
  run 1797699245926 ended: failure

== 1797699272842-outreach.yml (Dec 19, 11:54 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797702284499-outreach.yml (Dec 19, 12:44 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797703776123-boards.yml (Dec 19, 1:09 PM, success)
      ?  employer-37de5 (jazzhr) — list not read: fetch failed

== 1797703785189-outreach.yml (Dec 19, 1:09 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797705299076-outreach.yml (Dec 19, 1:34 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797706832990-discover.yml (Dec 19, 2:00 PM, success)
      employer_site: {"sources":79,"listed":8446,"listed_out":7412,"fetched":97,"postings":71,"eligible":5,"out":{"title not wanted":6118,"too far":290,"unchanged for longer than the window":922,"unchanged since read":110,"already held, not fetched":3,"older than the window":28,"abroad":5,"remote not 
      employer_site: {"sources":149,"listed":14989,"listed_out":14015,"fetched":129,"postings":45,"eligible":11,"out":{"title not wanted":13776,"abroad":12,"unchanged since read":60,"already held, not fetched":2,"unchanged for longer than the window":14,"too far":148,"read within the week":8,"older th
      employer_site: {"sources":146,"listed":7468,"listed_out":6635,"fetched":126,"postings":41,"eligible":9,"out":{"title not wanted":6459,"abroad":14,"unchanged since read":78,"older than the window":26,"too far":89,"employment type not chosen":1,"on a board already read":2},"held":2,"qualified":5,"
      employer_site: {"sources":152,"listed":7524,"listed_out":6744,"fetched":133,"postings":46,"eligible":16,"out":{"title not wanted":6559,"abroad":12,"unchanged since read":98,"already held, not fetched":5,"older than the window":32,"too far":69,"another state":2,"employment type not chosen":2,"on 
      employer_site: {"sources":140,"listed":18057,"listed_out":17149,"fetched":145,"postings":61,"eligible":10,"out":{"title not wanted":14565,"abroad":7,"already held, not fetched":13,"unchanged for longer than the window":2425,"older than the window":43,"too far":153,"another state":1,"employment t
      employer_site: {"sources":151,"listed":7674,"listed_out":7108,"fetched":123,"postings":35,"eligible":6,"out":{"title not wanted":6923,"abroad":10,"unchanged since read":108,"unchanged for longer than the window":18,"already held, not fetched":4,"older than the window":24,"too far":52,"employment

== 1797708380725-outreach.yml (Dec 19, 2:26 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== readers (P1-11)
  readers' saves, last 24 h: discover:education 0, discover:employer_site 60, discover:employer_system 15, discover:staffing 72, usajobs 0
  reader discover:education saved 0 in 24 h
  reader usajobs saved 0 in 24 h
  reader successfactors.yml did not run in 24 h
  reader jobposting.yml did not run in 24 h
  reader hotread.yml did not run in 24 h
  reader ukg.yml did not run in 24 h
  reader major-boards.yml did not run in 24 h
  reader natcat.yml did not run in 24 h
  reader mail.yml did not run in 24 h
```
