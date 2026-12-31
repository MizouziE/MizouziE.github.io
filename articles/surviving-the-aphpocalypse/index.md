---
title: "Surviving the APHPocalypse"
url: https://www.mizouzie.dev/articles/surviving-the-aphpocalypse/
date: 2026-12-09
description: "How a year of groundwork made PHP2Shell a non-event, and what our security review found after"
tags: ["laravel","PHP","web dev","artificial intelligence","security"]
related:
  - title: "Why Do My Pull Requests All Get Rejected?"
    url: https://www.mizouzie.dev/articles/why-do-my-pull-requests-all-get-rejected/index.md
  - title: "Laravel Live London 2026 Takeaways"
    url: https://www.mizouzie.dev/articles/laravel-live-london-2026-takeaways/index.md
  - title: "How to test protected functions with PHPUnit in your Laravel app"
    url: https://www.mizouzie.dev/articles/how-to-test-protected-functions-with-phpunit/index.md
  - title: "Undefined type 'Spatie\\Permission\\Models\\' . 'Permission' | 'Role' | 'HasRoles'"
    url: https://www.mizouzie.dev/articles/undefined-type-spatie-permission/index.md
  - title: "10x was real, but a few of them x's need to reciprocate"
    url: https://www.mizouzie.dev/articles/10x-was-real-but-a-few-of-them-xs-need-to-reciprocate/index.md
---

# Surviving the APHPocalypse

![APHPocalypse Now Redux](https://www.mizouzie.dev/images/aphpocalypse-now-redux.png)


## 21 October

PHP shipped emergency patches for PHP2Shell (the APHPocalypse, as I've been calling it, mostly to myself) and within hours people were scanning the internet for servers that hadn't caught up yet. Some organisations, [governments among them](https://www.theregister.com/security/2026/10/22/php2shell-puts-dozens-of-uk-government-services-out-of-service/5304840), took their sites offline while they waited to patch. We didn't have to. The app I work on, a Laravel platform that a large UK retailer relies on every single day, stayed up the whole time.

I'd love to tell you that was down to something clever we did that week. It wasn't. Our hosting, Laravel Cloud, was [working directly with the PHP Foundation](https://laravel-news.com/php-critical-security-release) and got a heads up the evening before the patches went public. They told us exactly what would happen in the run up, then [did exactly that](https://laravel.com/blog/php-critical-vulnerability-response-updates). What we _had_ done was spend the year before getting off our old hosting and onto theirs.

So this post is about that groundwork, and about the week long security review we ran straight afterwards (mostly with Claude Code) to check whether "we're fine" was actually true, or just something we were telling ourselves.

## Why PHP2Shell was so nasty

Most vulnerabilities live in application code, which means your own validation, auth and middleware at least get a chance to stop a bad request before it does any damage. PHP2Shell lived in the PHP engine itself. Two memory safety bugs (CVE-2026-109618 and CVE-2026-109619) could be triggered while PHP was still parsing the request, before a single line of your app had even run. No login needed. The affected versions went all the way back to PHP 5.4... which covers an awful lot of the internet.

The fixes landed in [8.5.12](https://www.php.net/ChangeLog-8.php#8.5.12), [8.4.27](https://www.php.net/ChangeLog-8.php#8.4.27), [8.3.36](https://www.php.net/ChangeLog-8.php#8.3.36) and [8.2.35](https://www.php.net/ChangeLog-8.php#8.2.35). [F5 Labs](https://f5.com/labs/articles/php2shell-exploitation-attempts-observed) saw thousands of exploit attempts within the first day, and [exploit tooling](https://socradar.io/blog/php2shell-exploit-tooling-attacker-server/) probing for multipart upload progress behaviour turned up not long after. Around the same time, news broke about the [eMudhra certificate problem](https://www.helpnetsecurity.com/2026/10/21/emudhra-certificates-private-keys-compromised/), which was a handy reminder that the certificates your app trusts on the way _out_ matter just as much as whatever is coming in.

PHP2Shell itself was [found with the help of frontier AI models](https://www.theregister.com/security/2026/10/22/php2shell-puts-dozens-of-uk-government-services-out-of-service/5304840), and that's a big part of why we turned the same kind of tools on ourselves. If they can find holes in PHP, they can _probably_ find a few in our app too.

## The first few days

Unexciting... which was the whole point.

Laravel Cloud patched the PHP runtime for us, kept us informed beforehand and delivered exactly what they said they would. We also asked them about PHP's `session.upload_progress` setting, seeing as the exploits were probing for upload progress behaviour, and they'd already looked into it and confirmed no changes were needed. Cloudflare, which comes bundled with Laravel Cloud, gave us [an extra layer of protection](https://laravel.com/blog/php-nodejs-vulnerabilities-post-mortem) in the hours before the patch went live.

Our part was keeping our own development and CI images in step, and using the breathing room to take a harder look at ourselves. Here's roughly how it went;

| When | What happened |
| --- | --- |
| 20 Oct, evening | Team alerted to the eMudhra certificate authority compromise, and an internal advisory created for the PHP vulnerabilities |
| 21 Oct, morning | Work on the eMudhra certificate problem started, Cloudflare mitigations researched, and Laravel Cloud confirmed patches for both issues were coming with no downtime |
| 21 Oct, afternoon | PHP patches went live on production, with no downtime |
| 21 Oct, late afternoon | Internal Docker images, development tooling and team laptops updated, and the affected eMudhra root certificates confirmed removed from our systems |
| 21 Oct, end of the day | Patches independently confirmed, and request logs from the announcement up to the patch checked, with nothing suspicious found |
| 22 Oct | Docker and CI images set to follow PHP 8.4 so patches arrive automatically, image updates moved from monthly to weekly, a Cross-Origin-Opener-Policy header added and local Docker ports bound to localhost |
| 23 Oct | Session encryption evaluated, and file upload validation tightened on the server side |
| 26 Oct | Recon for the deep security review began |

The image change is the one I'd point other teams at. Pinning to an exact patch version _feels_ safe, but it means someone has to notice every single release and go and bump it. Following the minor version means the next fix just turns up on its own. Much less faff.

## A year of groundwork

The reason it was so boring is that all the hard work happened in the twelve months before. The app has been up and running for well over a decade (I've [written about that before](/articles/then-now-after/)), and at Laracon EU in February 2025 we set ourselves the target of moving it to Laravel Cloud. That turned out to be two big pieces of work.

The first was the hosting itself. We were on a bare bones host where we'd had to handle pretty much everything ourselves, and moving off it meant unpicking all of that.

The second was the task jobs. Because of that hosting, a lot of our background work was managed in code. Every task job ran inside a worker class that was basically a `while (true)` loop, which kept itself alive and restarted itself if anything happened to the worker process. It did its job for years, but Laravel's queues handle all of that properly these days, so we rewrote the task jobs as queued jobs that are designed to fail and retry cleanly. Strictly speaking, that _probably_ wasn't a blocker for the move. We value our sanity, so we did it first anyway.

Being on the framework's own platform, with support we actually trust, has turned out to be a good call. Our previous host had its services offline until 9pm that evening, and had been holding us back on PHP 8.4, whereas Laravel Cloud let us move to 8.5 in the middle of the review itself. Without all that, a platform managed patch simply wouldn't have been on the table.

A big shout out here to my colleague [Jack Bayliss](https://github.com/jackbayliss). Remember the guy I mentioned in [my post about rejected PRs](/articles/why-do-my-pull-requests-all-get-rejected/), sitting in 15th place for contributions to the framework? That's Jack, and he's only gone and climbed since. We pushed the envelope so hard and for so long that he's become one of Laravel's leading contributors along the way, second only to Taylor over the past year. **Incredible** work from him. If you build with Laravel, there's a fair chance you've benefited from that push without even knowing it.

The rest is just how the team works day to day, and none of it was built with PHP2Shell in mind either. The gist is;

- A fast CI pipeline we actually trust, with a parallel test suite on Paratest, browser tests with Dusk, and static analysis on every pull request. When a patch lands, "did this break anything?" gets answered in minutes rather than by crossing our fingers.
- A test that snapshots the gate on every one of our roughly 260 routes, so if a route ever loses its permission check, it shows up as a diff in review.
- Locked down GitHub Actions workflows, checked by zizmor and actionlint on every change (I'm saving zizmor for its own post).
- Dependabot with cooldowns, so updates arrive daily but wait a few days after release before we take them. That protects us from a hijacked release without leaving us stale.
- An automated ZAP scan that runs weekly and reports straight to the team.
- Sensible defaults in the app itself, like a nonce based content security policy, a strict server side password policy with expiry, and an IP allow list on customer accounts.

If I had to boil this whole post down to one thing, it'd be this; the day a big vulnerability drops is the _worst_ possible day to find out your deploy pipeline is slow, flaky or scary. Funnily enough, ours has only got faster since.

## Recon first

With the patch out, we paused the usual sprint to check our confidence was actually earned. Before anyone reviewed anything, I asked Claude to map out the app and its attack surface, and I was explicit that this was reconnaissance, not the review itself.

The ground rules mattered more than the prompt, if I'm honest. It was read only, so no edits, no migrations, no database writes and no querying table contents. It had to refer to secrets by name and never print a value. Anything inferred rather than confirmed had to be marked as such, and anything that looked like a real vulnerability went into a "noticed in passing" list instead of turning into a rabbit hole (I know all about rabbit holes). It split the work across subagents and came back with a profile of the app covering entry points, auth, data, files, config, supply chain and existing safeguards, plus a proposed way to split the review into areas.

Then I had it cross check that profile against our own handbook, and that second pass changed a _lot_. One issue dropped from high to low once we confirmed the dev only routes it relied on are never installed in production. Others went up, because the handbook showed where a piece of data ended up and who could read it. It also showed that the security overview we share with our customer was reaching the end of its useful lifetime.

We triaged the lot into three tiers. Tier 1 got fixed immediately, Tier 2 became issues, and Tier 3 was documentation and decisions. That shaped the deep review into ten areas, each sized for one person in a day or two, so about 13 to 14 person days in total.

## Running the review with Claude Code

Each area had its own checklist and its own prompt, and every prompt started by reading a shared set of ground rules. Feel free to steal them;

1. Don't change application code. The only thing you may add is tests that demonstrate a suspected issue.
2. Don't touch data. No migrations, no writes, nothing against anything except a local database.
3. Never print a secret. Refer to it by name only.
4. Don't re-report what's already known, but do say if its planned fix looks incomplete.
5. A suspected issue isn't a finding until it's reproduced, either with a failing test or with exact instructions for a person to check the live system.
6. If anything looks critical, say so at the very top.

Rules 2 and 3 aren't new, to be fair. We're super careful about data integrity, and there are lots of rules, separations and checks in place to make sure customer data is never anywhere near something an LLM can read, even by mistake. Never printing a secret is a standing rule too. I spelled them out at the top of every prompt anyway, because I've lost count of the times Claude has told me "sorry, my mistake"... so call it being overly careful.

Rule 5 did the heavy lifting. Agent output was treated as leads, never findings. Each confirmed issue came with a failing test on a dedicated branch, so the fix and its proof could ship together. During triage, several issues that looked high priority turned out not to be real once tested, and two that looked routine actually were. Without that rule, we'd have ended up with a big pile of very confident rubbish.

The ground rules paid off in a way I didn't expect, too. The supply chain agent ran `which` on one of my shell aliases and found a GitHub token sitting right there in the output. Mine. I'd defined the alias in double quotes, so my shell expanded the token's environment variable when the alias was created and stored the actual value inside it. Anything that read the alias could see it. The agent reported it without repeating the value, and I rotated the token straight away. The proper fix is not having secrets sitting on our laptops at all, so pulling them from a password manager on the command line, only when they're needed, is on the list. Your laptop is part of your attack surface too... embarrassingly so, in my case :see_no_evil:

### What would I do differently?

My first move was to start one agent per area, all ten at once, on the biggest model. They chewed through over 90% of my usage limit before any of them had even finished reading the code. Not my finest moment :sweat_smile:

So I paused everything and changed tack. The areas that are mostly checklists and config (developer access, supply chain, platform, integrations, output encoding and sensitive data) ran one at a time on a smaller model. The areas that need real reasoning about code paths (authorisation, authentication, file handling, search and our automated rules) got the bigger model, again one at a time, with me nervously checking my usage before each one. Not to save money, I just really didn't want to hit the cap and have to stop working.

The smaller model was fine where the reproduce rule could catch its mistakes. The catch is that the rule protects you from false positives, not from what a model _misses_. So for those areas I read the coverage notes a lot more sceptically. If an agent tells me it found nothing, I want to see the list of what it actually looked at before I believe it.

Once the reports were in, I broke the agreed findings up myself and raised each one as its own GitHub issue under a single parent, so the team could review them and pick them up like any other work.

## So, how secure were we?

Pretty secure, as it turns out. And a bit more so now. The deep review across all ten areas found nothing critical or high, and most of the medium findings were already being worked on before we started looking.

The recon did turn up a couple of serious things though, and I don't want to pretend otherwise. Passwords could end up in request logs, and old private keys were still sitting in git history. Those went straight to the top of the queue and were fixed separately from the review. The keys were either confirmed as already rotated or rotated as a precaution. I'd rather tell you that than claim a clean sheet, and honestly, finding exactly this sort of thing is the reason you review your security when you think you're fine.

The two mediums I like best are good examples of bugs no scanner would ever find;

- The IP allow list was only checked at login, so a session cookie stolen from an allowed IP worked from anywhere afterwards. It now checks on every request, with the ranges cached so it costs next to nothing.
- Changing your password skipped the reuse check. The rule looked the user up by the email in the request, and the change password form never sent one, so the check just quietly passed. You could "change" to your current password every time it expired and never _really_ change it.

Then there was the weird one, and this one's on us. We keep our config files as bare as possible and put the defaults we actually want straight into the `env()` helper. We had set the session driver that way, defaulting to Redis, and seeing as we never set `SESSION_DRIVER` ourselves, the assumption was that the default was what we were running. When I first looked at session encryption, though, I'd checked and found the driver set to cookie in Laravel Cloud's secrets, which sit separately from the environment variables. Cookie sessions are already encrypted, so I decided we didn't need it. Simple. It wasn't that nobody checked. We had. We just came away with two different pictures of the same setting and didn't realise until later. Once it clicked, we corrected it on the platform and in our own config, and switched session encryption on to match. With sessions held on the server, logging out properly ends a session, rather than relying on a cookie the server can't take back. If you lean on `env()` defaults like we do, check what your platform sets for you, because your default only kicks in when nothing else has set the value first.

The rest of the work fell into a handful of areas;

- Authentication and session handling
- Keeping sensitive data out of logs
- Encrypting stored personal data
- File uploads and automated file transfers
- Database and platform configuration
- The build and deployment pipeline
- Keeping developer machines and access tight
- Bringing the documentation back in line with reality

In total we raised around 50 issues, counting older ones we folded in along the way, and at the time of writing well over half are closed. The rest include process changes, such as settling how long we keep request logs and recording the decisions behind our build inputs, and bringing our documentation back in line with reality, which only drifted so far because of our marathon to modernise the app in the first place. They're on a hardening plan for this quarter and already being worked through.

## A checklist, obviously

I [reviewed The Checklist Manifesto](/tldr/the-checklist-manifesto/) on here earlier in the year, so it'd be rude not to end with one;

- [ ] Could you ship a PHP patch to production today, through your normal pipeline, without anyone holding their breath?
- [ ] Do your images follow a minor version, so patch releases arrive without someone having to notice them first?
- [ ] Does every workflow start with no permissions, and is every third party action pinned to a commit SHA?
- [ ] Do your dependency updates have a cooldown, and do `composer audit` and your JS audit run in CI?
- [ ] Is every route's gate recorded somewhere a reviewer will see it change?
- [ ] Do you know which of your settings come from your platform's defaults rather than your own config?
- [ ] What can one stolen developer laptop or token reach, and is it more than it needs to?
- [ ] Patching stops the next attack, but have you checked you weren't already compromised? We went through our request logs for the window between the announcement and the patch.
- [ ] If you use AI agents for security reviews, does every finding need a failing test before it counts?

## Where that leaves us

In a good place, and with a plan to keep it that way. Since the review we've also [bumped PHPStan up a level](/articles/whats-the-point-of-all-the-static-analysis/) and pushed test coverage further. We'll keep reading advisories as they land, keep the platform current and keep the automated checks running.

Honestly, the review didn't really change how we work. It just proved the way we already worked was worth the effort. That was a bit of a pat on the back, and after the marathon of the last year, we'll take it.
