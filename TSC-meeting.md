# 2021-07-30
## Agenda
- PTSC Chair election
- Nominate [no1wudi](https://github.com/no1wudi) from Xiaomi Corp to TSC member
- PTSC Meeting cadence and time discussion
- Communication setup (Zulip，TSC email address，blogs)
- Approving code commit practice
- Open 

## Meeting time and bridge
Location/Local Time/Time Zone/UTC Offset
- Beijing (Chna - Beijing),	 Friday July 30, 2021 at 8:00:00 am,	CST,	UTC+8 hours
- Portland (USA - Oregon),	                 Thursday July 29, 2021 at 5:00:00 pm,  PDT,	UTC-7 hours
- Corresponding UTC (GMT),	                 Friday July 30, 2021 at 00:00:00	

This meeting is open to everyone who is interested. Please send email to xin.wang@intel.com for the **bridge** info. 	 

## Meeting notes
- PTSC Chair election
  - xwang98 （xin.wang@intel.com）, 5 votes
- Nominate [no1wudi](https://github.com/no1wudi) from Xiaomi Corp to TSC member
  - no1wudi has submitted 20 patches, including ricsv AoT support, Nutx OS support. XIP for AoT is WIP
  - Future focuses: Wasm for IoT, TEE
  - Votes: 5, pass
- PTSC Meeting cadence and time discussion
  - Bi-weekly, two timeslots - one for PRC/Europe audience and one for US/PRC audience
- Communication setup
  - discussion board: https://bytecodealliance.zulipchat.com/#narrow/stream/290350-wamr 
  - no need for public contact mailbox for now
  - use BA blog
- Approving code commit practice
  - Wenyong is the approver for now, eventually, we will use the code owner model 
  - Wenyong will assign other TSC members to review a patch if needed
- Source debugging feature - Tang wei
  - Rebase and validation is WIP
- Roadmap
  - GC: under reading spec, one meeting a week. please send email to xwang98 if you want to join the discussion
  - Type import/type function reference: 
  - Java support
  - multiple modules
  - wasi-nn
- Optimizations
  - performance
  - compilation time, lazy compile, parallel compilation