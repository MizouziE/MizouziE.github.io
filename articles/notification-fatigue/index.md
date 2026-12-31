---
title: "Notification Fatigue"
url: https://www.mizouzie.dev/articles/notification-fatigue/
date: 2026-12-20
description: "I went looking for proof that notification fatigue was their fault, not mine, only to find it isn't really anybody's"
tags: ["web dev","productivity","mental health","security"]
related:
  - title: "10x was real, but a few of them x's need to reciprocate"
    url: https://www.mizouzie.dev/articles/10x-was-real-but-a-few-of-them-xs-need-to-reciprocate/index.md
  - title: "Tum | Modo | Postea"
    url: https://www.mizouzie.dev/articles/then-now-after/index.md
  - title: "L.I.F.T - the anti-advice that could save you"
    url: https://www.mizouzie.dev/articles/l-i-f-t/index.md
  - title: "Surviving the APHPocalypse"
    url: https://www.mizouzie.dev/articles/surviving-the-aphpocalypse/index.md
  - title: "3 things the best senior developers do"
    url: https://www.mizouzie.dev/articles/best-senior-developer/index.md
---

# Notification Fatigue

![The White Rabbit checking his pocket watch, by John Tenniel](https://www.mizouzie.dev/images/im-late-for-a-very-important-date.png)


Tuesday morning and I've done my usual couple of hours of deep-work before my colleagues wake up and start trickling onto Slack with the "Good Morning" messages (they're not lazy, I live in a different timezone!) and as with most mornings, shortly after they've started to roll in, I fire back my usual "School run" message as my kid will be at the school gates soon. Only difference is that today I follow up with "...and excuse my silence later on the call, I'll be on the road listening in on my phone" as I was conscious of the scheduled call we'd been looking forward to for a couple of weeks would fall exactly on the school bell. My apology wasn't met with the acknowledgment that I expected. Instead a "lol, don't worry it got moved" to which I replied "whut??" in genuine confusion. I had seen the date in my calendar, I had made a mental note that it would clash with my parental responsibilities, therefore I had made sure my earbuds were fully charged and slack was updated on my phone so I wouldn't either be rude and miss it, or force the whole team to reschedule.

A few minutes later, the meeting organiser themselves chimed in with a "Sam, what are you on about?" and then dropped a screenshot of me having accepted the re-schedule request... damn, have I finally lost my last marble?? Then it clicked that this same meeting had been re-scheduled even once before this one that I had absent-mindedly accepted. I **immediately** went on the defensive and started googling alert fatigue. I need science to back me up here. This keeps happening. We are forever having meetings scheduled and rescheduled. _It's not my fault! It must be theirs!_

One search result led to another, and I quickly found that it is indeed not _my_ fault... but it is not _theirs_ either. It is how brains respond to alert systems in almost every organisation in many different situations, and it has been studied a lot.

## A Disclaimer

I'm a developer in a five-person company which thankfully has no daily stand-up. However we do have a mix of planning calls, progress calls, whole-team catch-ups and a one-to-one with the managing director to juggle. The one-to-ones are helpful, never any kind of progress check. Instead they are checking everyone's happy, workloads are fine, nothing's blocked. That's the irony though, as often a check-in designed to look after my well-being becomes one more thing I stop reading.

By my rough count, of every three call invites, two get rescheduled at least once and one gets moved two or three times. It's possible that my inbox holds more reschedule notices than invites. It feels like a barrage every day, even though it is not, seeing as when I checked it's one or two bursts in a week. But feeling that it is constant when it really isn't is just another part of the fatigue, and the cost is that I've ended up numb. When a burst arrives I click accept on all of it without looking at the time. Tuesday was just the day it showed.

## This isn't unheard of here

My team is far from ignorant to what I am alluding to, and to be honest the fact we have documented defense _against_ this kind of thing has a sweet kind of irony. One of our roles has a defined and regular task of ensuring that our Slack `#incidents` channel is not filling up with repeated alerts. A repeating alert signals an underlying problem to fix, so it must be fixed before it becomes white noise, or worse, ends up enveloping another unrelated or more serious problem. We learned that second one the hard way once when we missed a serious exception when it first occurred because it was sandwiched between other regular-at-the-time signals we had all unwittingly tuned out.

That framing is held up by [Google's SRE guidance](https://sre.google/sre-book/monitoring-distributed-systems/) (it started life as Rob Ewaschuk's [My Philosophy on Alerting](https://docs.google.com/document/d/199PqyG3UsyXlwieHaqbGiWVa8eMWi8zzAn0YfcApr8Q/mobilebasic)), which says every alert should be urgent, important, actionable and real, and that noting something "paged again" doesn't count as taking action, so we're doing it right there. Perhaps, though, it needs consideration when it comes to all notifications, even non-system-monitoring ones.

## Is it just me?

I can't speak for everyone on my team, I don't know if it get's to anyone as much as it seems to for me.

It may be my situation that makes it feel so expensive. Approaching 40. Pre-teen kid. Full-time working partner. I have to juggle other tasks and responsibilities throughout the day, so stuff needs a bit of planning and during the hours between 8ish and 6/7ish, work takes priority so a scheduled call can determine who has to pick the kid up from school, or take him to the dentist, or when I can start the washing machine.

Last-minute changes wind me up and can _feel_ disrespectful, as if my time doesn't matter. As much as I know I shouldn't take it personally, unfortunately, I often do.

That's all personal experience though, and this is what I was trying to prove and back up with studies. What I found though, made me look at it in another light altogether.

## Proof, albeit not what I expected

The first thing I had to get my head around was that I didn't actually _ignore_ the notification. Ignoring is a choice, and I'd at least have known I'd made it. What I did was process it without thinking, so my cursor hit accept and my head never got involved. That's autopilot, a habit my brain had formed for me one harmless update at a time, which is a different thing altogether. The odd part is that I'm numb to the notifications while still being sore about what each move costs me, and both of those are true at the same time.

Psychologists have been poking at this for years. A team at Brigham Young University scanned people's brains and tracked their eyes while showing them the same security warnings again and again. [Vance and colleagues (2017)](https://www.cl.cam.ac.uk/events/shb/2017/vance1.pdf) found that attention on a warning drops sharply from the **second** time it's seen and keeps falling across a five-day working week. They describe habituation as an obligatory brain response rather than wilful carelessness, which is about as close to an excuse as I'm ever going to get :sweat_smile:

The same paper points to an earlier study that looks exactly like my calendar scenario, because the update I missed looked exactly like the ones before it apart from the date. Bravo-Lillo and colleagues found that once people had got used to a dialog box, only 14% of them noticed when its wording changed.

And it's not just me, as the sheer volume everyone's dealing with is ridiculous. Microsoft's [Work Trend Index](https://www.microsoft.com/en-us/worklab/work-trend-index/breaking-down-infinite-workday) from June 2025 puts the average worker at 117 emails and 153 Teams messages a day, and the most-pinged fifth of workers get interrupted roughly every two minutes, which makes it about 275 times a day! One in ten scheduled meetings is booked at the last minute too. Next to that my one or two bursts a week sound pretty tame. An older study from [Gloria Mark and colleagues](https://www.ics.uci.edu/~gmark/chi08-mark.pdf) found that interrupted people actually finish their work _faster_, just with more stress and time pressure, and fast is exactly what my accept click was.

## New perspective reaffirmed that evening

Even though it was an interesting lesson to learn, all that really came of it was that I did not respond to being called out for my lapse in concentration. I'd done some reflecting and perhaps even lightened up about it all, but the very same evening I saw the same phenomenon play out before my very eyes.

It was the release day of Dune part III, and a friend and I had been and (re-)watched Dunes parts I and II in preparation over the previous days. As we sat through our space opera I felt my phone vibrate in my pocket, so I glanced at the screen and it was the misses. Had better read it. She'd forwarded [a news link](https://maramuresonline.ro/alerta-extrema-ro-alert-in-maramures-alarma-aeriana-din-cauza-unei-posibile-incursiuni-de-drone/) and explained that her mum had called her, worried because up (3 hours north of us) where she lived they had all received an alert on their phones' emergency broadcast system to take cover in basements as a drone had been spotted near Romanian airspace. I replied with questions, as you'd expect, and skimmed the article. Then a few minutes later every phone inside the cinema let out that horrendous wail. We had the same emergency broadcast. Startled, all the film-fans quickly took out their phones and read the alert.

![RO-ALERT extreme alert warning of a possible drone incursion and telling people to shelter in basements](https://www.mizouzie.dev/images/ro-alert-drone-incursion.png)


Then, the phenomenon happened. Everyone pretty much just put their phones away and carried on watching the movie.

See, the thing is, we had one of these a few weeks ago. A girl in a neighbouring municipality had gone missing and we all had an emergency broadcast. And a few months before that we had a week or two of emergency broadcasts about stormy weather, which every time turned out to not be much more than a bit af rain.

We're numb.

And, just to add to it, the "drone" turned out to be [just a weather balloon](https://www.euronews.ro/articole/alerta-extrema-ro-alert-in-maramures-populatia-avertizata-asupra-unei-posibile-in)

## How do we go numb?

That cinema was acting out a story we all heard as kids, the boy who cried wolf. The difference is that somebody has actually measured it. Shlomo Breznitz, a psychologist at the University of Haifa, wrote _Cry Wolf_, a book on the psychology of false alarms, back in 1984 (Nautilus has a [good write-up of it](https://nautil.us/crying-wolf-in-an-age-of-alarms-592929/)). In his lab experiments people were warned they were about to get a painful electric shock, and then the shock was called off. Each time a warning came to nothing, people trusted the next one a little less.

James Bliss took it further in his [1993 dissertation](https://stars.library.ucf.edu/rtd/3614/). About 90% of his participants didn't respond to every alarm. Instead, they matched how often they responded to how often the alarm had turned out to be real, which goes by the name of "probability matching". Nobody sits down and decides to do that, we just quietly ration our attention according to an alarm's track record.

It's not only about how often alerts turn up, though, it's also about who they're for. The missing girl was in a neighbouring municipality and the drone was three hours north. Both were real and both mattered to somebody, but neither was about anyone sat in that cinema, and I think our brains had worked that out before we'd even finished reading.

For a sense of scale, RO-ALERT sent [2,743 messages](https://observatornews.ro/eveniment/sondaj-8-din-10-romani-care-primesc-notificari-roalert-se-simt-mai-in-siguranta-in-viata-de-zi-cu-zi-595811.html) in the first nine months of 2024, and 1,880 of them were about bears! When most of the emergency alerts on your phone are about a bear wandering around a town you've never been to, it doesn't take long for the next one to get the same glance. [Sutton and Wood (2025)](https://scholarsarchive.library.albany.edu/ehc_fac_scholar/20) looked at phone alerts in the US and found that warning fatigue comes down to how often alerts arrive, how relevant they are and what they actually say, and that it ends with people getting desensitised, complaining and eventually opting out altogether.

That last step is well under way in Texas. [RAND found](https://www.cbsnews.com/texas/news/amber-alert-problem-texans-tune-out/) 29.5% of Texans have turned off at least one type of alert, the highest rate in the US, and Amber Alerts are the ones switched off most. The states that send the most Amber Alerts have the most people opting out, and Texas often sends them statewide, so a missing child at one end of an enormous state pings everybody at the other end.

Over here, a [survey of Romanians from autumn 2024](https://observatornews.ro/eveniment/sondaj-8-din-10-romani-care-primesc-notificari-roalert-se-simt-mai-in-siguranta-in-viata-de-zi-cu-zi-595811.html) found 48% say they follow the instructions, 43% filter alerts by how important they seem and 9% usually ignore them. That cinema was the 43%, me included.

## There is a bigger version of this at play

For developers, 2026 has been one long alert storm. [More than 100,000 CVEs](https://www.theregister.com/a/5309882) have been published this year, over double 2025, mostly because AI is now finding bugs at a scale no team of humans ever could. Back in February, FIRST [forecast a median of about 59,000](https://www.infosecurity-magazine.com/news/first-forecasts-record-50000-cve) for the whole year, and we sailed straight past it.

It honestly feels like there's a 9.5, a 9.6 or a 9.7 every single week. So when does it end? According to the people counting them... it doesn't. The folks at VulnCheck reckon we'll look back one day and remember when it was "only" 100K.

And yet only about 1.4% of this year's CVEs have actually been exploited in the wild, so most of the flood is wolves that never turn up. The ones that do turn up are getting quicker though, as the median gap between disclosure and exploitation [fell from 120 days in 2025 to 80 days](https://www.scworld.com/brief/artificial-intelligence-drives-record-surge-in-software-vulnerabilities) in the first half of this year.

Even the severity scores cry wolf. Daniel Stenberg, who leads curl, had CISA score one of his project's bugs a 9.1 "critical", and after he [protested](https://daniel.haxx.se/blog/2025/01/23/cvss-is-dead-to-us/) it was knocked down to a 3.4 "low".

But sometimes the wolf is real. [PHP2Shell](/articles/surviving-the-aphpocalypse/) was one, with governments taking their sites offline over it, and even though our groundwork meant it was a non-event for us on the day, we still spent a week on a security review afterwards to make sure we weren't just telling ourselves we were fine.

This is Breznitz and Bliss at the scale of a whole industry. When most of the 9.x alerts don't apply to us, we learn to skim them, and the one that does apply has to fight its way through the same channel as all the rest. The way out looks a lot like our Slack rule, which is to prioritise by what's actually being exploited and what's actually exposed rather than by whichever number is loudest, and that's pretty much Stenberg's point too.

## Wrap up

So it's the same story in four different settings. The meeting had already moved before, so the latest update was just one more wolf. Everyone in that cinema had already had storm warnings that turned out to be a bit of rain and a missing girl in a neighbouring municipality, so the drone was one more wolf too. Our own handbook already treats an exception that fires every day as a bug rather than noise, we've just never thought to apply that to calendars. And the CVE flood is the same thing for the whole industry, 100,000 alerts a year with about 1.4% of them actually requiring a real response.

The wolf does sometimes come, though. My mistake cost nothing more than a bit of embarrassment in Slack, but elsewhere it costs a lot more. Back in May a drone really did [hit a block of flats in Galați](https://www.capital.ro/dsu-cere-cetatenilor-sa-nu-ignore-mesajele-de-urgenta-aceste-mesaje-nu-sunt-o-gluma-intregul-sistem-ro-alert-vine-in-sprijinul-cetateanului.html), injuring two people, and the emergency services ended up urging everyone who'd switched RO-ALERT off to turn it back on. Hospitals have the same problem at a far scarier scale, as somewhere between [72% and 99% of clinical alarms are false](https://www.ncbi.nlm.nih.gov/books/NBK555522/) and the Joint Commission [linked 80 deaths](https://psnet.ahrq.gov/issue/medical-device-alarm-safety-hospitals) to alarm problems between 2009 and 2012, with alarm fatigue the most common contributing factor.

Even the alerts I don't act on aren't free. [Stothart and colleagues (2015)](https://www.psychologicalscience.org/news/motr/youre-distracted-even-when-you-ignore-that-text.html) found that just _receiving_ a call or text, without even looking at it, caused more mistakes on an attention task, about as many as actually using the phone. And [Kushlev, Proulx and Dunn (2016)](https://www.interruptions.net/literature/Kushlev-CHI16.pdf) had 221 students spend a week with their alerts on and a week with them off, and the week with them on brought more inattention and hyperactivity. So every one of those reschedule bursts was costing me something, even the ones I clicked straight through.

The thing I keep coming back to is that "accepted" isn't the same as "understood", and "received" isn't the same as "heeded". The screenshot proved I clicked, and the cinema proved everyone read the alert. Neither of them proves anybody was really listening.

So what am I going to do about it? The research mostly points one way, which is fewer alerts, and making the ones that matter look different. The bits I'm going to try are:

- When a change really matters, change the channel too. A one-line Slack message ("heads up, the call is now in January") breaks the pattern in a way another calendar update can't, which is pretty much what Vance and colleagues recommend, making new information on a familiar-looking alert actually _look_ new.
- Open rescheduled invites before accepting them, and never accept one straight from a pop-up notification again. Then glance at tomorrow's calendar each morning, since attention partly recovers overnight and a fresh look should catch what a knackered click missed.
- Treat the calendar like our `#incidents` channel. If the same thing keeps firing without anyone needing to act on it, that's a problem to fix rather than noise to tune out, and a meeting that keeps moving is probably worth a quick chat rather than another update.

Every notification that day did exactly its job. The calendar update arrived and got accepted, and the alert in the cinema went off loud enough to drown out a sandworm and got read by everyone in the room. It's just that nobody was really there to receive them, me included.
