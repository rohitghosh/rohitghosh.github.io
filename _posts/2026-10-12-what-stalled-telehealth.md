---
layout: post
title: What Stalled Telehealth?
comments: true
excerpt: "In spring 2020 almost a third of US doctor visits moved onto a screen. Today it's about six in a hundred, even though telehealth is cheaper, faster, liked and allowed. So what stalled it, and what would it take for AI care not to stall the same way?"
---

In March 2020, American medicine did something it had resisted for twenty years. It moved onto screens, in a few weeks. Medicare waived its rules on video visits in days *([KFF](https://www.kff.org/medicare/what-to-know-about-medicare-coverage-of-telehealth/))*, and between April and June almost a third of visits at the health systems in Epic's records happened on a screen *([Epic Research](https://www.epicresearch.org/articles/telehealth-utilization-higher-than-pre-pandemic-levels-but-down-from-pandemic-highs))*.

Then it came back down. And stopped. For four years now it has sat at 6 to 7 of every 100 visits. In 2024 it was 6.3% of all US physician visits, by our count from the government's Medical Expenditure Panel Survey *([MEPS](https://meps.ahrq.gov/mepsweb/data_stats/download_data_files.jsp))*.

![Figure 1: Telehealth spiked, then settled](/images/what_stalled_telehealth/fig1-spike-and-plateau.svg){: style="margin:auto; display:block;"}

*Figure 1. Quarterly to September 2023 from [Epic Research](https://www.epicresearch.org/articles/telehealth-utilization-higher-than-pre-pandemic-levels-but-down-from-pandemic-highs), then monthly from Epic's [telehealth tracker](https://www.epicresearch.org/data-tracker/telehealth-trending/). The small step in late 2023 is where the two releases join.*

That number has bugged me for a while, because on paper telehealth should have kept going. It needs no exam room and no receptionist, so it's cheaper to run. It saves the patient about two hours of driving, parking and waiting for every visit *([Ray et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC8085714/))*. Three in four people who've used it say it was as good as being there *([Spaulding et al. 2024](https://pubmed.ncbi.nlm.nih.gov/38452337/))*. And most of what was loosened in 2020 is still loose. Cheaper, faster, liked and allowed, and still stuck at 6%. In any other industry somebody would have been fired by now.

It matters more today than it did in 2020. AI is about to make a remote consult almost free. If AI care is just telehealth, only way cheaper, it will walk into whatever wall telehealth walked into. So before believing in it, I wanted to know what that wall is made of.

So I went looking for the culprit. Captain Renault in *Casablanca* had the right idea: round up the usual suspects.

## So, the usual suspects

**The rules.** Before 2020, Medicare, the government's insurance for the over-65s and the payer whose rules most others copy, paid for video visits only in narrow cases, like a rural patient sitting inside a clinic. In March 2020 it started paying for visits from home. Those flexibilities have been extended again and again since, with two brief lapses, and now run to the end of 2027 *([CMS](https://www.cms.gov/files/document/telehealth-faq-updated-10-09-2026.pdf))*. If the rules were the brake, the brake has been mostly off for six years.

**The money.** Twenty-four states require private insurers to pay the same for a telehealth visit as for an office visit *([CCHP](https://www.cchpca.org/resources/state-telehealth-laws-and-reimbursement-policies-summary-fall-2026/))*, and studies of those laws find modest bumps in use at best *([Tanase et al. 2026](https://pmc.ncbi.nlm.nih.gov/articles/PMC12841563/))*. So in much of the country a doctor earns the same either way. Hold on to that thought. It matters, just not the way you'd expect.

**The patients.** Here the evidence cuts both ways. Most people who've used telehealth rate it well. But in a 2022 national survey, 84% of those who'd been offered it and passed said they preferred to see someone in person *([HINTS 6](https://hints.cancer.gov/docs/Briefs/HINTS_Brief_53.pdf))*. Preference is real. The question is whether it's the whole story.

**Broadband.** Patchy internet is a real friction for video. But phone visits count as telehealth too, and they need no broadband at all.

**The licences.** A doctor needs a licence in the patient's state. That limits who can see whom across state lines, not whether your own doctor sees you on video.

Each suspect explains a little. None of them explains the strangest thing in the data, which is how unevenly remote care is spread. Split US visits by what they actually need, and the 6% falls apart.

![Figure 2: Remote share by what the visit needs](/images/what_stalled_telehealth/fig2-remote-by-need.svg){: style="margin:auto; display:block;"}

*Figure 2. The remote shares are measured in [MEPS 2024](https://meps.ahrq.gov/mepsweb/data_stats/download_data_files.jsp); which visit needs what is our model, from each visit's condition and specialty.*

A visit that needs only a conversation is almost ten times as likely to happen remotely as one that needs an exam.

Rules, money, taste and broadband don't care whether your visit needs a stethoscope. If they were the whole story, all three bars would sit low together. Something is sorting visits by whether somebody needs to touch you, listen to you or look at you. That's the first fingerprint, and it's on the exam.

The second fingerprint is stranger. Even the talk-only visits, the ones with nothing physical in them at all, are only 29% remote. Yet some American systems run several times the national share, with the same Americans on the same broadband. The VA did 24% of all its visits by phone or video in fiscal 2023 *([GAO](https://www.gao.gov/products/gao-24-106743))*, against 6.3% for the country. Kaiser Permanente did a third of its primary care that way *([Flournoy et al. 2024](https://www.ajmc.com/view/telehealth-insights-from-an-integrated-care-system))*. Same patients, same pipes. What's different is who's in charge of the visit.

Two suspects, then. Whoever decides how a visit happens. And the exam.

## So who decides how you see the doctor?

Think about your last check-up. Odds are you didn't pick the date. "Come back in three months." "Let's recheck that in two weeks." About two-thirds of US office visits (65% in 2019) are routine chronic care, prevention or care around a surgery: visits the clinic schedules, rather than ones the patient calls about *([NAMCS 2019, Table 10](https://www.cdc.gov/nchs/data/ahcd/namcs_summary/2019-namcs-web-tables-508.pdf))*. How often you come, and in what form, is mostly set by the clinic.

Now look at how the clinic is paid. Most American doctors work in fee-for-service: a fee for each visit, test or procedure. A video visit pays the same as an office visit, or less. And if the remote visit can't finish the job and you have to come in anyway, that's a second visit, and a second fee. In fee-for-service, a leak isn't a cost. It's another invoice. Nobody has to scheme for this to happen. You only have to not fix a calendar that pays you either way.

So who pays for the leak? The insurer (the "payer", in American) picks up the extra visit, the ER trip, the admission. But the payer doesn't book your next appointment. And you, the one taking the afternoon off, would skip a trip with every remote visit, but you can't tell whether you needed to come in at all. Did I really need that recheck? It's the credence problem from my *[last](https://rohitghosh.github.io/2026/09/30/iron-carbon-phase-diagram-in-economics/)* *[two](https://rohitghosh.github.io/2026/10/08/is-insurance-the-right-shape-for-healthcare/)* articles: when you can't judge what you needed, somebody else decides for you.

![Figure 3: Who decides, who pays, who waits](/images/what_stalled_telehealth/fig3-who-decides.svg){: style="margin:auto; display:block;"}

*Figure 3. Under fee-for-service, the clinic decides the next visit and the payer pays for it. An owner is both.*

The one who sets the cadence doesn't pay for it. The one who pays for it doesn't set it. And the one who sits in the waiting room can't judge it.

A few places don't work this way. Kaiser Permanente, America's best-known exception, is the insurer and the doctors at once: members pay it a fixed amount a year, and every extra visit, ER trip or hospital stay comes out of its own pocket. The VA does the same for veterans, and the NHS for most of Britain. Call them owners. Paid per member rather than per visit, an owner carries the whole episode, from the first call to the last follow-up.

Hand an owner telehealth and you'd expect it to push everything remote, since every remote visit is an exam room it doesn't need. It doesn't. The reason is the leak.

## So what does a remote visit actually save?

Per contact, quite a lot. A remote contact needs no exam room and nobody to walk you to it, and a phone call takes less of the doctor's time. Weighted by Medicare's own split of what a practice spends (about half on the clinician, a quarter on staff, a quarter on rent and everything else), a phone contact costs about two-thirds of an office visit, and an async message, where the doctor answers your write-up, under a third *(model, using the [Medicare Economic Index](https://www.federalregister.gov/documents/2022/11/18/2022-23873/medicare-and-medicaid-programs-cy-2023-payment-policies-under-the-physician-fee-schedule-and-other) weights and measured visit times)*.

But the bill that matters is the episode: the whole thing, from "my knee hurts" to "my knee is fine". A remote contact that can't finish the job doesn't save a visit. It adds a step. You come in anyway, two days later. Or you don't, it gets worse, and you end up in the ER, which costs as much as 6 to 10 office visits. A hospital admission costs as much as 76 to 135.

That extra care is the leak, and it isn't small. At Kaiser in 2021, 6 to 8 of every 100 remote visits were followed by an in-person visit within a week, against 1.3 after office visits *([Reed et al. 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC11382601/))*. And it climbs with how much the decision depends on an exam:

![Figure 4: The leak by condition](/images/what_stalled_telehealth/fig4-leak-by-condition.svg){: style="margin:auto; display:block;"}

*Figure 4. Extra in-person visits within 7 days per 100 remote visits, compared with office visits for the same kind of problem. Kaiser Permanente primary care: adults in 2021 ([Reed et al. 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC11382601/)), children in 2022 ([Casey et al. 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11584922/)).*

Mental health barely leaks, because the conversation is the exam. Blood pressure and diabetes leak a little, because the numbers can be read at home. A child with a fever leaks a lot, because somebody has to look.

Zoom out from primary care to every specialty and the order holds. The measure there is cruder: it counts every in-person visit in the same specialty within three months of a telehealth visit, including the ones that would have been booked anyway. But it covers 35 million visits.

![Figure 5: In-person follow-up after telehealth, by specialty](/images/what_stalled_telehealth/fig5-followup-by-specialty.svg){: style="margin:auto; display:block;"}

*Figure 5. Every specialty with 50,000 or more telehealth visits, March 2020 to May 2022 ([Epic Research](https://epicresearch.org/articles/telehealth-visits-unlikely-to-require-in-person-follow-up-within-90-days), Table 2).*

Not every one of those is a leak. Some were booked anyway, like the next prenatal check. But the order is hard to miss. Where the visit is a conversation, as in genetics, nutrition or mental health, remote care mostly finishes the job. Where the decision rests on looking, listening, testing or pressing (eyes, hearts, surgery, pregnancy), remote visits end in the clinic several times as often.

For an owner, the sum is simple: what the cheaper contact saves, minus what it leaks.

Here's the uncomfortable bit. An owner that keeps its clinics saves surprisingly little per remote contact. The room and the receptionist are paid for whether you come in or not, so it saves only the doctor's minutes, about 8% of a visit. That gives it a leak budget of about 8 office visits' worth per 100 remote episodes. One ER trip blows it *(model)*.

So on today's numbers an owner roughly breaks even on remote care. Over 30 days, the chronic, talk-only and mental-health episodes that members choose to do remotely save it 2 to 12% of a visit; the acute ones (a new cough, a twisted ankle) cost it 8 to 11% *(model)*. Pushing acute problems remote is worse. In Sweden, patients whom a triage nurse steered to an online doctor instead of an in-person one went on to have 21 to 27 more in-person visits per 100 within a month, and 10 to 11 more trips to the ER or urgent care. The authors' verdict: the follow-ups eat most, if not all, of the saving *([Dahlstrand, Le Nestour and Michaels](https://personal.lse.ac.uk/michaels/Dahlstrand_Le-Nestour_Michaels_Online_Doctors.pdf))*. On our numbers, an owner doing that today loses a quarter to a third of a visit on every episode it pushes, whether or not it keeps its clinics *(model)*.

## So what happens when someone owns the episode?

Remote care goes up, a lot. Then it stops again.

We've met the owners already: the VA at a quarter of all its visits, Kaiser at a third of its primary care. In England's NHS, only about 60% of GP appointments are face to face *([RCGP, from NHS England data](https://www.rcgp.org.uk/representing-you/key-statistics-insights))*. Apply owned-system behaviour to every specialty in the US and remote care lands at about 24% of all visits, nearly four times today *(model; 17 to 31% depending on how often owners handle exam-type problems by phone)*.

Notice what moved it. Not a gadget, not a law. Just who decides. In the model, about 18 of every 100 visits switch to remote. About 7 never needed an exam (a conversation, a blood pressure check, test results). About 11 are exam-type problems that members choose to handle by phone anyway: the rash, the sore back, the "is this normal?". My read, a deduction rather than a measurement, is that this is mostly members choosing, not the owner pushing. The owner breaks even, so it simply stops holding visits in, and people do the rest to skip the trip.

Price didn't move Kaiser's share. Remote was already copay-free there in 2016 to 2018, when members picked it for only 14% of their bookings, almost all by phone *([Reed et al. 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC7301227/))*. Across its regions the share then rode on habit and infection risk, from 59% of primary care visits in 2020 to 48% in 2021 and 32% in 2023, with no sign of a price change *([Flournoy et al. 2024](https://www.ajmc.com/view/telehealth-insights-from-an-integrated-care-system))*.

And then the owner stalls, at about a quarter. Ownership changes who decides. It doesn't change what a remote visit can see. Of every 100 visits, 55 are held in person by an exam or test, needed or just wanted, and 17 need a pair of hands: a vaccine, an injection, a procedure *(model)*. An owner can be as rational as it likes. It still can't listen to your chest over the phone.

You'd think better home gadgets would close that gap, and they help. But without an owner, most of what they free stays in the clinic. In the model, ideal home tools would make three of every four visits doable remotely, and fee-for-service medicine would still hold about two-thirds of those in person, landing at about 24% remote: where an owner already gets with today's tools. A better tool in a system nobody owns is a faster car in a traffic jam.

## So what if a remote visit cost almost nothing?

This is where AI walks in. Not the robot doctor from the films. Something more boring and much more useful: an async contact. The patient answers structured questions and adds photos and whatever data they already have, an AI drafts the assessment, and a clinician reads it and signs it off in a minute or two. That costs perhaps $2 to $10. An office visit costs about $120. To a fee-for-service clinic, a $5 contact replacing a $120 visit is lost revenue. To an owner, it's cost it stops carrying.

It changes the owner's sum completely. Remember the leak budget, the leak an owner can absorb before remote stops paying? For an owner that keeps its clinics, it goes from about 8 office visits' worth per 100 remote episodes to 39 to 46 *(model)*.

With that much room, three things happen, each to a different pile of visits.

**Price.** With remote nearly free, every patient who switches is worth far more to the owner, so it finally pays to charge more for coming in. In one small survey, patients valued an in-person visit at about $39 more than a video one *([Cao et al. 2026](https://pmc.ncbi.nlm.nih.gov/articles/PMC13287406/))*. In a national one, a $20 gap moved about a quarter of those who preferred in-person to video *([Predmore et al. 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8637257/))*. The model stretches that to a $50 premium converting nearly 60% of the people who would otherwise come in for something remote could handle. That's an extrapolation, not a measurement.

**Triage.** The async contact becomes the first stop even for exam-type problems, and a clinician brings in only the ones who need the exam. About a quarter of the patients pushed this way still come back in person, close to what the Swedish study found (21 to 27 more in-person visits per 100).

**The front door.** When asking is nearly free, people ask about things they'd never have booked a visit for. The model adds about 8 new contacts per 100 of today's visits, a judgement call backed by what has been measured: in the US, 88% of direct-to-consumer telehealth visits for respiratory infections were new use rather than replacements *([Ashwood et al. 2017](https://pubmed.ncbi.nlm.nih.gov/28264950/))*, and in Sweden about half of free app consultations among young adults were extra demand rather than a replacement for a doctor's visit *([Ellegård, Kjellsson and Mattisson](https://doi.org/10.1093/ej/ueag016))*.

Add it all up for an owner that keeps its clinics, and remote care goes from 24% to... 31%.

Thirty-one. AI makes the remote contact an order of magnitude cheaper, and the share moves seven points, most of it new contacts that were never visits to begin with. The pile of visits held in person by an exam doesn't move at all. Something is still in the way, and it's made of bricks.

## So what's in the way? The owner's own buildings

Remember the 8%? That was the bricks talking. Once a clinic is built, staffed and leased, it costs about the same whether you fill it or not. An empty exam room doesn't send back its rent. So even with a $5 contact, pushing an acute problem remote-first saves an owner with clinics somewhere between −6% and +7% of a visit per episode, once you count the patients who come back and the few who end up in the ER *(model)*. Not worth the risk. So it uses AI for the easy wins, and keeps examining people in the building it has already paid for.

Now shrink the clinics: fewer rooms and staff as visits move, or buy in-person care from someone else instead of owning it. A remote contact now saves the room as well, but every return visit costs a whole visit. At today's prices that still doesn't pay for acute problems: even a clinic-light owner loses a quarter to a third of a visit on each one it pushes remote. The $5 contact is what flips it.

| Leak an owner can afford (office visits' worth per 100 remote episodes) | Keeps its clinics | Shrinks its clinics |
|---|---|---|
| Today's phone or video contact | 8 | 27 |
| An AI-drafted async contact | 39 to 46 | 92 to 98 |

*Model. "Shrinks" means cutting rooms and staff as visits go remote, or buying in-person care from others instead of owning it.*

With a leak budget of 92 to 98, the owner can afford for some patients to come back. Pushing acute problems remote-first now saves 30 to 50% of a visit per episode, as long as pushed patients don't pile into the ER much more than Kaiser's did *(model)*. Triage finally pays.

Remote care goes to 43%, counting the new contacts.

In *Field of Dreams*, the voice says "If you build it, he will come." Clinics run on the sequel: once you've built it, you need them to come. The building is an accomplice to the first suspect. The owners that exist mostly own clinics, and a clinic is a standing vote for in-person care.

Two honest caveats. First, the 43% depends on the ER. If pushed patients use it the way Sweden's did, the same push swings anywhere from losing 39% of a visit to saving 34% *(model)*: the owner who closes buildings had better be right about who needs to come in. Second, it assumes someone with a rash responds to a price gap half as much as someone who only needs to talk. Nobody has measured that. If they don't respond at all, it's 31%; if they respond fully, 55% *(model)*.

## So what's left?

Even here, with an owner, nearly free AI triage and fewer buildings, about 40 of every 100 of today's visits still happen in person because of an exam *(model)*. A second rebuild from the 2024 survey puts it at 35, with muscles, joints and injuries the biggest pile, and children's ear, fever and breathing problems leaking fastest *(model)*.

These are the visits AI can't talk its way through. A model can take a flawless history and still not know whether the belly is soft, the eardrum is bulging or the knee is stable. Make the model as smart as you like. The thinking got cheap. The exam didn't.

Tennis spent a century arguing about line calls. The arguments didn't end because umpires got wiser. They ended when a camera could measure where the ball landed.

So here's the last thought experiment. Suppose tools existed that let an untrained person at home do the exams and tests these visits need, coached by AI, and good enough that a clinician trusts the result. It could be one device or a dozen; for this sum it doesn't matter. What would they do?

In the world with an owner and cheap AI care, they take remote care to about 65% of all contacts *(model, assuming tools that work for nearly every patient)*. Here's the whole story in one picture.

![Figure 6: The whole story, step by step](/images/what_stalled_telehealth/fig6-steps.svg){: style="margin:auto; display:block;"}

*Figure 6. Model of US physician visits: what each visit needs from NAMCS 2016–2019, calibrated to MEPS 2024 and to owned systems (Kaiser, the NHS, the VA); values rounded.*

Per 100 of today's visits there are then 110 contacts: 72 remote and 38 in person, against 94 in person today. What's left in the clinic is mostly what should be there: the jabs and procedures that need hands, the people who'd rather come in even at $50 extra (fair enough), and a small rump of exams no tool can do.

Two things stand out. The tools are the biggest single step here, 22 points, bigger than ownership's 17. And ownership and tools are complements, not rivals: each alone gets to about a quarter, together they reach about half, and with cheap AI care on top, about two-thirds *(model)*.

## So, what stalled telehealth?

Not the patients. Given the choice and nothing pushing them, they take about two-thirds of the visits that need only talk. Not the rules, mostly. It was three things standing in a line, each hiding behind the one in front:

1. **Nobody owns the episode.** The clinic decides how you're seen, gets paid per visit, and doesn't pay for the leak. That alone holds remote care near 6%, where an owner gets to about a quarter.
2. **The owners own buildings.** An owner with clinics saves only the doctor's minutes when a visit goes remote, so even nearly free AI care moves it only to about a third. Shed the rooms, and it's 43%.
3. **Nobody can examine you at home.** Past that point, what holds a visit in the clinic isn't who decides or what it costs. Somebody has to look, listen or press, and nothing on the patient's side of the screen does that in a way a clinician trusts.

AI helps with the first two. Nearly free care makes owning the episode pay better, and makes shedding the rooms worth the risk. It doesn't touch the last one. A smarter doctor on the other side of a screen still can't press where it hurts. Which is why I think that, for whoever owns the episode, the next big shift in remote care isn't a better doctor on the screen. It's the instrument on the patient's side of it.

Telehealth didn't stall because people didn't want it. It stalled because the people who decide don't pay, and the people who pay can't see.

## Notes on the numbers

**Measured, so you can check them** (each is linked where it first appears): the spike and the plateau (Epic Research); today's 6.3% remote share (our count from the 1.18 billion physician office and outpatient visits in MEPS 2024); why visits happen (NAMCS); remote shares in owned systems (the VA, Kaiser, England's NHS); the leak by condition (Kaiser Permanente adults and children); in-person follow-ups after telehealth by specialty (Epic Research); what happens to patients steered online (Kry, Sweden); the patient's time per visit; what patients think; what they say they'd pay to stay in person (surveys); and what a practice spends its money on (Medicare).

**Modelled:** what each visit needs (built from [NAMCS](https://cdc.gov/nchs/namcs/documentation/about-the-data-2019.html) 2016–2019 visit records, and rebuilt from MEPS 2024), and every step beyond what owned systems do today: owners across all of US medicine, cheap AI care, fewer clinics and ideal home tools. I built the model with Claude. The assumptions that move the answer most:

| Assumption | Range tested | What it moves |
|---|---|---|
| How far a price gap moves exam-type problems to start remotely | none, half, full | 31%, 43% or 55% with cheap AI care and today's tools |
| ER use by patients pushed remote | Kaiser-like or Sweden-like | Whether pushing acute care pays at all |
| Whether owners shrink their clinics | kept or shrunk | 31% or 43% |
| How often owners handle exam-type problems by phone | 15 to 35% | Ownership's level: 17 to 31% |
| New contacts that cheap care brings in | 5 to 11 per 100 visits | 2 to 5 points |
| How reliably home tools work | 75 to 100% of patients | Up to 14 points off the last step |
