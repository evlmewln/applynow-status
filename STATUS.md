# ApplyNow server status

Written 2026-12-20T12:19:22.325Z (UTC); code a4d12d4f on main.

```
runs since Dec 19, 7:19 AM EST: 190
  boards.yml       3 ok; last Dec 20, 5:21 AM on 8a9e6981
  discover.yml     4 ok, 2 FAILED; last Dec 20, 3:18 AM on 8a9e6981
  feeds.yml        2 ok; last Dec 19, 9:35 PM on 8a9e6981
  oracle.yml       0 ok, 7 FAILED; last Dec 20, 4:30 AM on 8a9e6981
  outreach.yml     0 ok, 38 FAILED; last Dec 20, 7:09 AM on a4d12d4f
  quick.yml        27 ok, 3 FAILED, 1 running; last Dec 20, 7:08 AM on a4d12d4f
  quickscore.yml   13 ok; last Dec 20, 2:41 AM on 8a9e6981
  storage.yml      1 ok; last Dec 20, 5:21 AM on 8a9e6981
  sweep.yml        26 ok; last Dec 20, 7:09 AM on a4d12d4f
  usajobs.yml      1 ok; last Dec 19, 9:35 PM on 8a9e6981
  watch.yml        49 ok, 12 FAILED, 1 running; last Dec 20, 6:43 AM on a4d12d4f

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

== 1797711371475-oracle.yml (Dec 19, 3:16 PM, failure)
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
      ok employer-0a1f1 — 30 read, 0 wanted, nearby and fresh
      ok employer-b486c — 3 read, 0 wanted, nearby and fresh
  oracle / Read Oracle portals: stopped at its time limit
  oracle: failed
  run 1797711371475 ended: failure

== 1797711404622-outreach.yml (Dec 19, 3:16 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797715914304-outreach.yml (Dec 19, 4:31 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797717455045-outreach.yml (Dec 19, 4:57 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797720501425-outreach.yml (Dec 19, 5:48 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797722028464-outreach.yml (Dec 19, 6:13 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797723553154-oracle.yml (Dec 19, 6:39 PM, failure)
      searching around home works on this feed
      sample from employer-afa80: {"Id":"text of 5","Title":"text of 25","PostedDate":"text of 10","PrimaryLocation":"text of 27","keys":["Id","Title","PostedDate","PostingEndDate","Language","PrimaryLocationCountry","[…]Id","HotJobFlag","WorkplaceTypeCode","JobFamily","JobFunction","WorkerType","Cont
      ok employer-afa80 — 9 read, 0 wanted, nearby and fresh
      sample from employer-c4358: {"Id":"text of 8","Title":"text of 17","PostedDate":"text of 10","PrimaryLocation":"text of 27","keys":["Id","Title","PostedDate","PostingEndDate","Language","PrimaryLocationCountry","[…]Id","HotJobFlag","WorkplaceTypeCode","JobFamily","JobFunction","WorkerType","Cont
      ok employer-c4358 — 17 read, 0 wanted, nearby and fresh
      ?  employer-0f3b9 ([oracle e1b28]) — nothing read
      ok employer-e4022 — 3 read, 0 wanted, nearby and fresh
      ?  employer-77a16 ([oracle 41ff2]) — nothing read
      ?  employer-7327e ([oracle 32b26]) — nothing read
      ok employer-4a764 — 1 read, 0 wanted, nearby and fresh
      ok employer-cbb21 — 16 read, 0 wanted, nearby and fresh
      ?  employer-05064 ([oracle 33dd1]) — nothing read
  oracle / Read Oracle portals: stopped at its time limit
  oracle: failed
  run 1797723553154 ended: failure

== 1797725107961-outreach.yml (Dec 19, 7:05 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797728084663-discover.yml (Dec 19, 7:54 PM, success)
      employer_site: {"sources":72,"listed":14573,"listed_out":13240,"fetched":100,"postings":72,"eligible":3,"out":{"too far":211,"title not wanted":12781,"already held, not fetched":4,"unchanged for longer than the window":159,"unchanged since read":141,"another state":3,"remote not wanted":4,"older
      employer_site: {"sources":50,"listed":8344,"listed_out":7549,"fetched":91,"postings":35,"eligible":2,"out":{"title not wanted":7212,"abroad":12,"unchanged since read":126,"too far":80,"already held, not fetched":3,"unchanged for longer than the window":145,"employment type not chosen":2,"older t
      employer_site: {"sources":155,"listed":8495,"listed_out":7720,"fetched":133,"postings":38,"eligible":9,"out":{"title not wanted":7190,"abroad":14,"unchanged since read":150,"too far":79,"read within the week":8,"already held, not fetched":2,"unchanged for longer than the window":279,"older than 
      employer_site: {"sources":152,"listed":16258,"listed_out":15439,"fetched":125,"postings":40,"eligible":3,"out":{"title not wanted":12807,"abroad":7,"unchanged since read":67,"already held, not fetched":3,"unchanged for longer than the window":2515,"too far":54,"another state":1,"older than the w
      employer_site: {"sources":153,"listed":11443,"listed_out":10749,"fetched":139,"postings":50,"eligible":4,"out":{"title not wanted":10346,"abroad":9,"already held, not fetched":13,"unchanged for longer than the window":125,"too far":268,"older than the window":42,"another state":1,"no place":1,"e
      employer_site: {"sources":155,"listed":15942,"listed_out":15020,"fetched":121,"postings":33,"eligible":6,"out":{"title not wanted":14653,"abroad":10,"unchanged since read":104,"unchanged for longer than the window":110,"already held, not fetched":6,"too far":140,"older than the window":27,"emplo

== 1797728109631-outreach.yml (Dec 19, 7:55 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797731122149-outreach.yml (Dec 19, 8:45 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797732656774-boards.yml (Dec 19, 9:10 PM, success)
      ?  employer-631b5 (bamboohr) — list not read: fetch failed
      ?  employer-838d1 (jazzhr) — list not read: fetch failed

== 1797732672053-outreach.yml (Dec 19, 9:11 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797735684552-oracle.yml (Dec 19, 10:01 PM, failure)
      ok employer-534f2 — 32 read, 0 wanted, nearby and fresh
      ?  employer-bb103 ([oracle 42c34]) — nothing read
      ok employer-5f23d — 7 read, 0 wanted, nearby and fresh
      ?  employer-e0bb0 ([oracle da62a]) — nothing read
      ?  employer-dc670 ([oracle 1a4b3]) — nothing read
      ok employer-0a1f1 — 31 read, 0 wanted, nearby and fresh
      ok employer-b486c — 18 read, 0 wanted, nearby and fresh
      ok employer-f694e — 2 read, 0 wanted, nearby and fresh
      ok employer-5e0b7 — 1 read, 0 wanted, nearby and fresh
      ?  employer-bf917 ([oracle ead26]) — nothing read
      ?  employer-415ee ([oracle 0f5fa]) — nothing read
      ok employer-81a8c — 15 read, 0 wanted, nearby and fresh
  oracle / Read Oracle portals: stopped at its time limit
  oracle: failed
  run 1797735684552 ended: failure

== 1797737224426-outreach.yml (Dec 19, 10:27 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797738632678-watch.yml (Dec 19, 10:50 PM, failure)
    storage.yml: not its hour
    mail.yml: last ran 1104 min ago, queued/-, attempt 1 -> running now
    questions.yml: last ran 1213 min ago, queued/-, attempt 1 -> running now
    date: invalid date ‘null’
    /var/lib/applynow/tmp/1797738632678-watch-0/runner/step-1163415-1797738635521-c43lxgarywa.sh: line 178: 1797738735 -  : syntax error: operand expected (error token is "-  ")
    started: 1; started again: 1
    mail: the turn comes round in 201 s
    mail: the panel answered 200 {"ok":true,"mail":"done","watch":"GitHub answered 403","holds":"in line: held 0, released 0, failed 0","pool":"nothing to change","scored_for":2,"counts":{"read":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"6 of 6","health":"1 to look at","calls":"off"}
    mail: turn taken
    backup clock: NOT WORKING (the panel cannot wake the clock; GitHub's own timer is the only way back in)
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: 14 request(s) to the panel for 6 people; done for now (nothing unread within the day, or three requests failed): 6
    scoring: 7 request(s); postings checked for fit: 59
    waiting 1011 s, then starting the next run

== 1797738733594-outreach.yml (Dec 19, 10:52 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797741859418-outreach.yml (Dec 19, 11:44 PM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797743332051-watch.yml (Dec 20, 12:08 AM, failure)
    apply.yml: never run -> never run; started
    feeds.yml: last ran 153 min ago, completed/success, attempt 1 -> not due
    successfactors.yml: last ran 930 min ago, queued/-, attempt 1 -> running now
    jobposting.yml: last ran 734 min ago, queued/-, attempt 1 -> running now
    hotread.yml: last ran 785 min ago, queued/-, attempt 1 -> running now
    discover.yml: last ran 254 min ago, completed/success, attempt 1 -> not due
    icims.yml: last ran 532 min ago, queued/-, attempt 1 -> running now
    adp.yml: last ran 153 min ago, queued/-, attempt 1 -> running now
    ukg.yml: last ran 1057 min ago, queued/-, attempt 1 -> running now
    smartrecruiters.yml: last ran 1418 min ago, queued/-, attempt 1 -> running now
    major-boards.yml: last ran 279 min ago, queued/-, attempt 1 -> running now
    phones.yml: last ran 785 min ago, queued/-, attempt 1 -> running now
    resolve.yml: last ran 1208 min ago, queued/-, attempt 1 -> running now
    indexes.yml: last ran 8809 min ago, completed/success, attempt 1 -> not due
    crawl.yml: last ran 879 min ago, queued/-, attempt 1 -> running now

== 1797743978171-outreach.yml (Dec 20, 12:19 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797745500822-outreach.yml (Dec 20, 12:45 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797747010705-quick.yml (Dec 20, 1:10 AM, failure)
  Error: spawn bash ENOENT

== 1797747027242-oracle.yml (Dec 20, 1:10 AM, failure)
      ok employer-a9e86 — 15 read, 0 wanted, nearby and fresh
      ?  employer-d807f ([oracle 24f8c]) — nothing read
      ok employer-4a211 — 53 read, 0 wanted, nearby and fresh
      ?  employer-9fe59 ([oracle 2d1c4]) — nothing read
      ?  employer-94641 ([oracle ce984]) — nothing read
      ?  employer-cdd6c ([oracle d2c88]) — nothing read
      ?  employer-6b268 ([oracle b61a8]) — nothing read
      ?  employer-af430 ([oracle [postcode]]) — nothing read
      ok employer-a0ae7 — 2 read, 0 wanted, nearby and fresh
      ?  employer-a57fe ([oracle 2f5f9]) — nothing read
      ?  employer-150e4 ([oracle 5e56d]) — nothing read
      ?  employer-8aea4 ([oracle 4f4bd]) — nothing read
  oracle / Read Oracle portals: stopped at its time limit
  oracle: failed
  run 1797747027242 ended: failure

== 1797747112109-outreach.yml (Dec 20, 1:11 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797750023709-discover.yml (Dec 20, 2:00 AM, failure)
      employer_site: {"sources":35,"listed":40150,"listed_out":39213,"fetched":49,"postings":176,"eligible":6,"out":{"title not wanted":748,"too far":170,"already held, not fetched":4,"unchanged for longer than the window":38285,"unchanged since read":141,"another state":2,"older than the window":36,"
      employer_site: {"sources":108,"listed":10044,"listed_out":9331,"fetched":76,"postings":28,"eligible":6,"out":{"title not wanted":8975,"abroad":10,"unchanged since read":161,"too far":193,"read within the week":8,"already held, not fetched":1,"unchanged for longer than the window":3,"no place":1,
      employer_site: {"sources":152,"listed":17927,"listed_out":17145,"fetched":102,"postings":36,"eligible":4,"out":{"title not wanted":14464,"abroad":7,"unchanged since read":112,"unchanged for longer than the window":2421,"too far":149,"already held, not fetched":1,"another state":1,"older than the
      employer_site: {"sources":153,"listed":10330,"listed_out":9717,"fetched":106,"postings":34,"eligible":1,"out":{"title not wanted":9374,"abroad":7,"unchanged since read":67,"unchanged for longer than the window":21,"too far":255,"already held, not fetched":3,"older than the window":23,"employment
      employer_site: {"sources":152,"listed":10124,"listed_out":9349,"fetched":99,"postings":30,"eligible":4,"out":{"title not wanted":8861,"abroad":13,"unchanged since read":146,"too far":325,"already held, not fetched":6,"unchanged for longer than the window":5,"older than the window":23,"employment

== 1797750031319-outreach.yml (Dec 20, 2:00 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797751533657-outreach.yml (Dec 20, 2:25 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797753021829-watch.yml (Dec 20, 2:50 AM, failure)
    storage.yml: not its hour
    mail.yml: last ran 1344 min ago, queued/-, attempt 1 -> running now
    questions.yml: last ran 1453 min ago, queued/-, attempt 1 -> running now
    date: invalid date ‘null’
    /var/lib/applynow/tmp/1797753021829-watch-0/runner/step-1685317-1797753033674-n08il8pot4.sh: line 178: 1797753062 -  : syntax error: operand expected (error token is "-  ")
    started: 1; started again: 1
    mail: the turn comes round in 222 s
    mail: the panel answered 200 {"ok":true,"mail":"done","watch":"GitHub answered 403","holds":"in line: held 0, released 0, failed 0","pool":"nothing to change","scored_for":1,"counts":{"read":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"6 of 6","health":"1 to look at","calls":"off"}
    mail: turn taken
    backup clock: NOT WORKING (the panel cannot wake the clock; GitHub's own timer is the only way back in)
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: 14 request(s) to the panel for 6 people; done for now (nothing unread within the day, or three requests failed): 6
    scoring: 9 request(s); postings checked for fit: 39
    waiting 1093 s, then starting the next run

== 1797753045823-discover.yml (Dec 20, 2:50 AM, failure)
      employer_site: {"sources":106,"listed":102,"listed_out":97,"fetched":67,"postings":9,"eligible":3,"out":{"unchanged for longer than the window":5,"title not wanted":60,"too far":7,"older than the window":29,"another state":2,"on a board already read":3},"errors":28,"forbidden":11,"crashed":4,"du
      employer_site: {"sources":147,"listed":143,"listed_out":140,"fetched":63,"postings":3,"eligible":3,"out":{"title not wanted":100,"unchanged for longer than the window":3,"too far":12,"older than the window":23,"another state":1,"abroad":1,"on a board already read":1},"held":2,"errors":30,"forbid

== 1797754733465-discover.yml (Dec 20, 3:18 AM, success)
      employer_site: {"sources":106,"listed":102,"listed_out":97,"fetched":67,"postings":9,"eligible":3,"out":{"unchanged for longer than the window":5,"title not wanted":59,"too far":7,"older than the window":30,"another state":2,"on a board already read":3},"errors":28,"forbidden":11,"crashed":4,"du
      employer_site: {"sources":144,"listed":2379,"listed_out":2049,"fetched":47,"postings":13,"eligible":3,"out":{"title not wanted":1799,"unchanged for longer than the window":223,"too far":9,"another state":1,"older than the window":18,"no date":9,"on a board already read":3},"not_modified":33,"err
      employer_site: {"sources":146,"listed":2408,"listed_out":2029,"fetched":69,"postings":11,"eligible":1,"out":{"title not wanted":1768,"unchanged for longer than the window":237,"too far":7,"older than the window":16,"abroad":2,"no date":9,"on a board already read":1},"errors":32,"forbidden":13,"c
      employer_site: {"sources":155,"listed":17645,"listed_out":16738,"fetched":103,"postings":34,"eligible":7,"out":{"title not wanted":16169,"abroad":12,"unchanged since read":136,"unchanged for longer than the window":18,"too far":395,"read within the week":8,"already held, not fetched":4,"older th
      employer_site: {"sources":146,"listed":2408,"listed_out":1939,"fetched":53,"postings":14,"eligible":4,"out":{"title not wanted":1577,"unchanged for longer than the window":330,"unchanged since read":1,"too far":10,"older than the window":21,"abroad":1,"no date":9,"on a board already read":2},"he
      employer_site: {"sources":147,"listed":143,"listed_out":140,"fetched":63,"postings":3,"eligible":3,"out":{"title not wanted":99,"unchanged for longer than the window":3,"too far":12,"older than the window":24,"another state":1,"abroad":1,"on a board already read":1},"held":2,"errors":30,"forbidd

== 1797754739590-outreach.yml (Dec 20, 3:18 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797757729707-watch.yml (Dec 20, 4:08 AM, failure)
    storage.yml: not its hour
    mail.yml: last ran 1423 min ago, queued/-, attempt 1 -> running now
    questions.yml: last ran 1532 min ago, in_progress/-, attempt 1 -> running now
    date: invalid date ‘null’
    /var/lib/applynow/tmp/1797757729707-watch-0/runner/step-1871316-1797757749573-w2ptc1utmhm.sh: line 178: 1797757780 -  : syntax error: operand expected (error token is "-  ")
    started: 3; started again: 1
    mail: the turn comes round in 102 s
    mail: the panel answered 200 {"ok":true,"mail":"done","watch":"GitHub answered 403","holds":"in line: held 0, released 0, failed 0","pool":"nothing to change","scored_for":5,"counts":{"read":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"6 of 6"}
    mail: turn taken
    backup clock: NOT WORKING (the panel cannot wake the clock; GitHub's own timer is the only way back in)
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: the sweep has its own run (in_progress, begun 2 min ago); nothing is read from here
    waiting 1323 s, then starting the next run
  run 1797757729707 ended: failure

== 1797757779130-outreach.yml (Dec 20, 4:09 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797759048852-oracle.yml (Dec 20, 4:30 AM, failure)
      ?  employer-de1d3 ([oracle af0cd]) — nothing read
      ?  employer-d8d4d ([oracle 10bc4]) — nothing read
      ?  employer-5fe3e ([oracle 40e5e]) — nothing read
      ok employer-ccf47 — 26 read, 0 wanted, nearby and fresh
      ok employer-b8781 — 33 read, 0 wanted, nearby and fresh
      ok employer-af1d2 — 27 read, 0 wanted, nearby and fresh
      ok employer-e31c5 — 29 read, 0 wanted, nearby and fresh
      ok employer-5e0b7 — 6 read, 0 wanted, nearby and fresh
      ?  employer-b5b79 ([oracle acdd3]) — nothing read
      ok employer-900fe — 13 read, 0 wanted, nearby and fresh
      ok employer-eeaa4 — 93 read, 0 wanted, nearby and fresh
      ok employer-81a8c — 29 read, 0 wanted, nearby and fresh
  oracle / Read Oracle portals: stopped at its time limit
  oracle: failed
  run 1797759048852 ended: failure

== 1797759072781-outreach.yml (Dec 20, 4:31 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797760553934-outreach.yml (Dec 20, 4:55 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797762043371-watch.yml (Dec 20, 5:20 AM, failure)
    storage.yml: last ran 1443 min ago, completed/success, attempt 1 -> due; started
    mail.yml: last ran 1494 min ago, queued/-, attempt 1 -> running now
    questions.yml: last ran 49 min ago, queued/-, attempt 1 -> running now
    date: invalid date ‘null’
    /var/lib/applynow/tmp/1797762043371-watch-0/runner/step-2047516-1797762055301-bu67v9n4o9s.sh: line 178: 1797762085 -  : syntax error: operand expected (error token is "-  ")
    started: 5; started again: 1
    mail: the turn comes round in 52 s
    mail: the panel answered 200 {"ok":true,"mail":"done","watch":"GitHub answered 403","holds":"in line: held 0, released 0, failed 0","pool":"nothing to change","scored_for":4,"counts":{"read":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"6 of 6","health":"1 to look at","calls":"off"}
    mail: turn taken
    backup clock: NOT WORKING (the panel cannot wake the clock; GitHub's own timer is the only way back in)
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: the sweep has its own run (in_progress, begun 2 min ago); nothing is read from here
    waiting 1348 s, then starting the next run
  run 1797762043371 ended: failure

== 1797762083022-outreach.yml (Dec 20, 5:21 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797762084811-storage.yml (Dec 20, 5:21 AM, success)
  job safeguards: skipped

== 1797764198113-watch.yml (Dec 20, 5:56 AM, failure)
    questions.yml: last ran 85 min ago, queued/-, attempt 1 -> running now
    date: invalid date ‘null’
    /var/lib/applynow/tmp/1797764198113-watch-0/runner/step-2151197-1797764214082-cntpshbmwr8.sh: line 178: 1797764237 -  : syntax error: operand expected (error token is "-  ")
    started: 1; started again: 1
    mail: the panel answered 200 {"ok":true,"mail":"done","watch":"GitHub answered 403","holds":"in line: held 0, released 0, failed 0","pool":"nothing to change","scored_for":1,"counts":{"read":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"6 of 6","health":"1 to look at","calls":"off"}
    mail: turn taken
    backup clock: NOT WORKING (the panel cannot wake the clock; GitHub's own timer is the only way back in)
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: 14 request(s) to the panel for 6 people; done for now (nothing unread within the day, or three requests failed): 6
    scoring: 8 request(s); postings checked for fit: 3
    waiting 1335 s, then starting the next run
    /var/lib/applynow/tmp/1797764198113-watch-0/runner/step-2151197-1797764271508-ipi89jmd6yj.sh: line 181: 2160266 Killed                  sleep "$left"
  watch: failed
  run 1797764198113 ended: failure

== 1797764235372-outreach.yml (Dec 20, 5:57 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797764840952-watch.yml (Dec 20, 6:07 AM, failure)
    questions.yml: last ran 96 min ago, queued/-, attempt 1 -> running now
    date: invalid date ‘null’
    /var/lib/applynow/tmp/1797764840952-watch-0/runner/step-2181687-1797764846544-rxji88vexe.sh: line 178: 1797764863 -  : syntax error: operand expected (error token is "-  ")
    started: 1; started again: 1
    mail: the panel answered 200 {"ok":true,"mail":"done","watch":"not due","holds":"in line: held 0, released 0, failed 0","pool":"nothing to change","scored_for":1,"counts":{"read":0,"sent":0,"failed":0,"told":0,"booked":0},"people":"6 of 6"}
    mail: turn taken
    backup clock: not its turn this time
  watch / Keep the time, then hand on
    breaker: handing on with closed.0.0.0
    reading: 14 request(s) to the panel for 6 people; done for now (nothing unread within the day, or three requests failed): 6
    scoring: 8 request(s); postings checked for fit: 64
    waiting 1337 s, then starting the next run
    shell-init: error retrieving current directory: getcwd: cannot access parent directories: No such file or directory
    handed on: the next run is started
  watch: a leg could not be run (ENOENT: no such file or directory, open '/var/lib/applynow/tmp/1797764840952-wat)

== 1797764862759-outreach.yml (Dec 20, 6:07 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797765521800-quick.yml (Dec 20, 6:18 AM, failure)
    quick, by system: {"workday":{"employers":57,"requests":89,"conditional":0,"not_modified":0,"limited":61,"errors":0,"refused":0,"new":0,"relevant":0,"saved":0,"cold":27},"ashby":{"employers":589,"requests":589,"conditional":589,"not_modified":587,"limited":0,"errors":0,"refused":0,"new":1,"relevan
    quick, slow-down answers: {"429":61,"503":0,"retry_after":0,"group_cools":5,"group_cool_ms":18203,"group_waits":88,"group_waited_ms":879628}; a system waited for as a whole (up to 10000 ms a time)
    quick, employers by interval: {"2h":7274,"1h":193,"0h":1399,"8h":8,"16h":64,"4h":25,"24h":2}
      person 3 of 6: kept 0, saved 0; no longer on their board, closed 0
      person 4 of 6: kept 0, saved 0; no longer on their board, closed 0
      person 5 of 6: kept 0, saved 0; no longer on their board, closed 0
      person 6 of 6: kept 0, saved 0; no longer on their board, closed 1
    quick: titles wanted only under another spelling (abbreviation, acronym, synonym): 0; set aside only by an exclusion's other spelling: 0
    quick: 0 saved waiting to be scored with the next hand-on.
    quick: state kept for the next run (3153 KB, sealed).
    quick: this run's counts recorded.
  quick / Keep what this run knew for the next (sealed): kept 1 path(s) for the next run
  quick / Let go of older ones
    older kept states let go
  quick: done

== 1797765535563-outreach.yml (Dec 20, 6:18 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797767055101-outreach.yml (Dec 20, 6:44 AM, failure)
    Warning: Cannot load "@[…]-rs/[…]" package: "Error: Cannot find module '@[…]-rs/[…]'

== 1797768560468-outreach.yml (Dec 20, 7:09 AM, failure)
      customer service       | Retail Sales Associate           |  36% ->  53% | 0 | sales, pos, counts, visual, merchandising, greet
      inside sales           | Account Manager                  |  66% ->  96% | 0 | hubspot
      inside sales           | Sales Development Representative |  90% ->  90% | 0 | generation, quarterly
      mean 54% -> 78% over 8 pairs
    [answers] Gemini 503; retrying in 1500ms.
    [answers] Gemini 503; retrying in 3000ms.
    [answers] Gemini 503; retrying in 6000ms.
    [answers] Gemini 503; retrying in 1500ms.
    [answers] Gemini 503; retrying in 3000ms.
    [answers] Gemini 503; retrying in 1500ms.
    [answers] Gemini 503; retrying in 3000ms.
    [answers] Gemini has no free allowance left for now; the local model is answering instead.
    /var/lib/applynow/tmp/1797768560468-outreach-0/runner/step-2323299-1797768568370-scmgcpo8arb.sh: line 1: 2323516 Killed                  node unit.mjs
  outreach: failed
  run 1797768560468 ended: failure

== readers (P1-11)
  readers' saves, last 24 h: discover:education 0, discover:employer_site 43, discover:employer_system 16, discover:staffing 1, usajobs 0
  reader discover:education saved 0 in 24 h
  reader usajobs saved 0 in 24 h
  reader successfactors.yml did not run in 24 h
  reader jobposting.yml did not run in 24 h
  reader hotread.yml did not run in 24 h
  reader icims.yml did not run in 24 h
  reader ukg.yml did not run in 24 h
  reader major-boards.yml did not run in 24 h
  reader natcat.yml did not run in 24 h
  reader mail.yml did not run in 24 h
```
