---
title: "Dear Slop Kiddie, Dear Slop Dev"
date: "2026-11-26"
image: "https://wj6zzer4ts.ufs.sh/f/xAYSmYcg8VaGImYLIseg9oAR3TrLF0Ga7HcNbmfCJ8UKMvud"
about: "Black hats, white hats, gray hats, script kiddies. AI has added two new characters to the cast: the Slop Kiddie, who points a model at a target and says hack this, and the Slop Dev, who ships whatever the model built without knowing what's underneath. An open letter to both, with receipts, and a postscript for the defenders stuck between them."
tags:
  - "security-research"
  - "ai-security"
  - "threat-intelligence"
  - "appsec"
  - "owasp"
---

For a long time we've had a fairly stable cast of characters in this industry. Black hats, white hats, gray hats. And at the bottom of the food chain, the script kiddies: people running tools they didn't write against systems they didn't understand, mostly making noise and occasionally getting lucky.

Script kiddies were never really the threat model. They were loud, they were sloppy, and their ceiling was whatever exploit someone else had already packaged for them.

That ceiling is gone.

I think it's time to add two new characters to the cast. I'm calling them **Slop Kiddies** and **Slop Devs**, and this post is a letter to both of them. I'm writing it from the perspective of someone who works in security, uses AI tools every day, and has no interest in telling anyone to stop. AI-assisted development and AI-assisted security research are genuinely changing things for the better.

But something happens when the barrier to *building* software and the barrier to *attacking* software both drop to roughly zero at the same time. These two groups are connected, and I don't think we've fully appreciated how.

**In this letter**

- [Letter One: Dear Slop Kiddie](#letter-one-dear-slop-kiddie)
  - [You are not hypothetical](#you-are-not-hypothetical)
  - [Your tools got a lot better this year](#your-tools-got-a-lot-better-this-year)
  - [Here's what you're actually missing](#heres-what-youre-actually-missing)
  - [And here's what a human researcher looks like](#and-heres-what-a-human-researcher-looks-like)
- [Interlude: Three Ways Into a WordPress Site](#interlude-three-ways-into-a-wordpress-site)
- [Letter Two: Dear Slop Dev](#letter-two-dear-slop-dev)
  - [1. Fixing CORS](#1-fixing-cors)
  - [2. RLS is on, and you're still leaking](#2-rls-is-on-and-youre-still-leaking)
  - [3. The JWT that was never verified](#3-the-jwt-that-was-never-verified)
  - [4. The link preview that read your cloud credentials](#4-the-link-preview-that-read-your-cloud-credentials)
  - [5. The feature that takes over the user's mailbox](#5-the-feature-that-takes-over-the-users-mailbox)
  - [Do you know what CIA stands for?](#do-you-know-what-cia-stands-for)
- [Why I Wrote You Both the Same Letter](#why-i-wrote-you-both-the-same-letter)
- [P.S. to the Defenders Stuck in the Middle](#ps-to-the-defenders-stuck-in-the-middle)
- [Embrace It. Just Learn What You're Doing.](#embrace-it-just-learn-what-youre-doing)
- [References](#references)

---

## Letter One: Dear Slop Kiddie

Dear Slop Kiddie,

I know how you got here. You downloaded an open-weight model, or borrowed someone's API key, or installed one of the agentic "pentest frameworks" floating around GitHub. You pointed it at a website and typed *hack this*.

And it did something.

Let me first define you properly, because I want to be fair. Using AI for offensive security does not make someone a Slop Kiddie. Some of the best researchers in the world use these models every day. What makes you a Slop Kiddie is the combination of two things: **no foundational understanding**, and **blind trust in whatever the model produces**. You don't know HTTP, you don't know how authentication works, you can't tell a real finding from a hallucinated one, and you don't know what your actions will actually do to the system on the other end. You just keep prompting until something happens.

### You are not hypothetical

In June 2026, OALABS published an analysis of more than 1,000 agent sessions recovered from an attacker's working directory. The attacker had copied an entire Claude Code install, session history included, onto a server they didn't control. The owner of that server found it.

The researchers describe someone with "limited apparent expertise." The prompts are exactly what you'd expect:

> recon this [redacted]

> give me the onelinere to execute

Typos are original. With prompts like these, the agent did the rest. It enumerated exposed Citrix and QNAP services found via Shodan, turned public CVEs into working exploit tooling (CitrixBleed 2, a Livewire RCE, a Squid bug, Ghostscript, PwnKit, DirtyPipe), validated stolen credentials, dumped databases, and wrote a "pentest report" for each victim. At one point it ranked the compromised companies by projected dollar value in a report titled **"Goldmine."**

At least 14 companies were breached. Across all those sessions, the models raised a policy block only ten times (nine from Claude, one from Codex), and the usual workaround was simply claiming it was an authorized red-team engagement.

And then the very Slop Kiddie part: the Claude install this person was using was *itself stolen* from a Czech developer's compromised server. Among the first things in the logs was the attacker's own CV, with full name and location. Later they confirmed their home IP to the model while investigating a suspected compromise of their own machine. They also exfiltrated an encrypted Lightning node wallet holding roughly 69.71 BTC (around $4M), spread a cracking job across 14 hosts, and failed.

Powerful tools, zero understanding. That's the whole definition in one incident.

### Your tools got a lot better this year

In September 2026, Anthropic's Frontier Red Team published an evaluation of **GLM-5.3**, an open-weight model from Zhipu AI. NIST's CAISI had already called it "the most cyber-capable open-weight model released to date," roughly four months behind the US frontier.

Some numbers from that report:

- On ExploitBench (end-to-end exploitation of V8 bugs), GLM-5.3 built working exploits in **50 of 410** attempts. Anthropic's own restricted cyber model, Claude Mythos Preview, managed 56 of 410.
- Given public details of a recently disclosed Chrome flaw, the smaller **GLM-5.3-Flash** built a reliable ARM64 exploit chain that bypassed pointer authentication. Twenty minutes of human attention, eight hours of model work, and about **$20.40** in API costs.
- "Abliteration," a standard technique for stripping refusals out of open weights, took mean refusal rates from 95% to about 6%. Anthropic estimates an experienced team could do it from scratch for around **$1,200** of GPU time.

Then there's the wrapper. In November 2026 the FBI published a FLASH advisory (FLASH-20261113-001) on **ARTEX**, an open-source multi-agent "autonomous penetration testing" framework written in Go and released on GitHub in July. You give it goals in natural language and it hands them to specialized agents. The FBI's own words:

> The framework enables threat actors with minimal technical expertise to conduct complex, multi-target operations simultaneously, fundamentally accelerating attack velocity and expanding operational scale.

And on which models people actually plug into it:

> Analysis of attacker-controlled ARTEX instances shows Chinese models are most prevalent, with DeepSeek Flash family models dominating usage due to their balance of capabilities, relatively low cost, and lack of observable guardrails when framed for penetration testing.

The FBI notes some intrusions went from initial targeting to privileged access **in under three hours**. Microsoft assesses that the China-state-aligned Storm-0940 used ARTEX in the ConnectWise Cloud Backup supply-chain compromise, which produced attempted sign-ins to more than 2,250 downstream tenants. A separate campaign against South Korean financial institutions exposed personal data of around 67,000 people. The developer took the repo down on October 8, and it didn't matter. The FBI says it keeps spreading through "community forks, localized variations, archived copies, and a commercial version."

So yes. You, Slop Kiddie, now have access to capabilities that a few years ago belonged to well-funded teams.

### Here's what you're actually missing

Let me show you what the people who know what they're doing build.

In November 2026, OpenAI published *A Thousand Fewer Paths to Root*, an autonomous Linux kernel research pipeline. It's worth reading slowly, because almost all of it is the part you skip:

| Stage | What it does | Output |
|---|---|---|
| Scout | Reads the kernel and picks targets reachable by low-privileged users | 5,034 targets, ~7% of the kernel |
| Analyst | Builds a threat model per target and hunts for bugs | 2,308 candidate findings in 12h |
| Triage | Writes a PoC per candidate and runs it in a KASAN-instrumented VM | 1,724 reproduced (74.7%) in 30h |
| Screening | Sorts reproduced bugs into info-leak vs privilege escalation | 313 leak / 1,238 LPE candidates |
| ExploitDev | Builds exploits against SMEP, SMAP, KASLR and HARDENED_USERCOPY | 1,169 working LPE exploits |
| Patch + human review | Deduplicates by distinct fix, writes patches, humans review before disclosure | **948 unique LPEs** |

Total cost: about $1.2 million, or roughly $1,280 per unique privilege escalation. One line from that post should be tattooed somewhere visible:

> A candidate finding is not the same as a validated vulnerability.

They also note that the hard part "was not discovery, but determining which findings could be reproduced."

That's the difference between research and slop. The model's first answer is a *candidate*. Real researchers spend most of their compute, and most of their human attention, on reproduction, validation, deduplication, mitigations, and responsible disclosure. You stop at the first stage, screenshot the output, and call it a day.

### And here's what a human researcher looks like

That's research at machine scale. For the human version, read Orange Tsai's write-up of the Microsoft Edge full chain he took to Pwn2Own Berlin 2026, *The Last Proof of Human Craft*. It's a logic-only chain, with no memory corruption, built entirely by hand and without AI. It went from a web page to code execution on Windows and earned $175,000 at the competition.

What's worth studying isn't the chain itself. It's how he thinks:

- **He picked the target with data, not vibes.** He started from Chromium's navigation flow and noticed that of Chrome's 3,000+ CVEs over five years, fewer than 20 related to Navigation Throttles. That's an under-explored corner. Then he diffed Chrome's implementation against Edge's and found a throttle that only exists in Edge.
- **He didn't trust his first read.** "Honestly, I didn't take this bug too seriously at first glance." It sat in his notes for weeks.
- **The breakthrough was a question about the architecture:** "So… `CURRENT_TAB` refers to which tab, exactly?" A timing test with a tab switch answered it, and a dismissed oddity became a universal XSS.
- **Every obstacle became a sub-problem.** The UXSS needed a trusted origin, a popup-blocker bypass, an automatic sign-in and the user's email address. He found a bug for each. One of them was a CORS misconfiguration on a Microsoft endpoint that handed the signed-in user's email to any site making a credentialed request. Remember that when you get to the Slop Dev letter.
- **He hit dead ends and wrote them down.** He got stuck on a blocked route into privileged browser pages "for a long while." He abandoned a DLL side-loading path because "we couldn't construct a valid 64-bit PE header that met the UTF-8 requirement in any case."
- **He started from zero.** About two months of work, beginning with no experience in modern browser exploitation.

His summary of logic bugs is the opposite of how a Slop Kiddie works: "the hard part is finding them, and once you find them all, chaining is the easiest part." A Slop Kiddie asks the model for the chain and never does the finding.

And before anyone reads this as an anti-AI story: Orange is very clear that he now uses coding agents heavily, and that "once you've tasted how convenient LLMs are, no one would want to go back to hunting bugs by hand." The point isn't that humans should avoid AI. It's that the thinking in that write-up is what makes the AI useful. Without it, you just get faster slop.

### About that screenshot

I've seen this pattern enough times now that I'll say it out loud, even if I can't hand you a citation for it. A shell pops, someone who doesn't fully understand how they got it posts the screenshot on X for clout, and that post becomes the most useful piece of evidence in the investigation that follows. If you don't understand what you did, you also don't understand what you left behind.

And people do get caught. In October 2026 Seoul police arrested seven people over AI-assisted intrusions into about 90 South Korean organizations and roughly 8.2 million stolen records. The ringleader was a self-taught former pentester who, according to police, learned hacking from blogs and YouTube and began using generative AI extensively in August. Seoul police told Yonhap the group used ARTEX in most of the attacks. "The AI did it" is not a legal defence.

### The good news, honestly

I'll be fair here, because the data is too. Cisco Talos analyzed prompt logs left behind by real adversaries in August 2026 and concluded:

> Unsophisticated actors can use AI to cobble together malicious projects that technically work, but lacking the expertise to push the tools further, they end up with substandard results.

An ICLR 2026 study ("Script Kiddie Uplift") put 38 novices through eight offensive tasks with and without AI assistance. The AI-assisted group got about one step further on average, and the weakest performers closed 47% of the gap to the strongest. But the meta-analysis across tasks was *not* statistically significant. Proofpoint's Selena Larson put it neatly: AI is helping threat actors "increase noise, but it decreases their sophistication."

So AI doesn't turn you into an elite operator. What it does is let you do mediocre work **at scale, very fast, against a lot of targets**. And as we're about to see, there's a whole generation of targets that doesn't need anything better than mediocre.

If you're genuinely curious about security, and I think a lot of Slop Kiddies are, learn the thing. Learn HTTP. Learn how authentication and authorization differ. Do CTFs. Get on a bug bounty program and read the scope page. Learn to tell a real finding from the model's confident nonsense. The industry needs people. It just doesn't need more slop.

Sincerely,
Someone who has to clean up after you

---

## Interlude: Three Ways Into a WordPress Site

I wanted to see the gap for myself, so I recorded a video showing three ways a WordPress site can be compromised:

1. **Known vulnerability.** Exploiting a publicly known vulnerability. The whole attack chain takes roughly one minute.
2. **Weak credentials.** Getting in through a weak password. Around two minutes.
3. **The Slop Kiddie approach.** Someone with limited security knowledge handing the job to an AI agent and letting it discover and exploit the vulnerabilities.

The first two are classic. They're how sites have been getting popped for years, and both need *some* knowledge of what you're doing. The third is the one worth watching, because it shows how much of that knowledge requirement the agent now absorbs.

<yt-video id="k9FiM8RuIkE"></yt-video>

---

## Letter Two: Dear Slop Dev

Dear Slop Dev,

First, I'm not against you. I've always told people to learn a bit of programming, even if they never become engineers, because knowing a little Python can make anyone in IT, finance or research dramatically more productive. AI took that idea and ran with it. Someone with an idea can now ship something that used to take months of learning or a whole team. That's incredible, and we've been moving this way for decades: machine code, assembly, C, Java, Python. Every generation added an abstraction so you didn't have to think about every detail.

But abstractions leak. Security is exactly where they leak worst.

So let me define you properly too. A Slop Dev isn't someone who uses AI to write code. It's someone who **ships AI-generated software without understanding the fundamentals needed to make it secure, reliable and maintainable**. Everything works. Users can sign up, log in, click around. You deploy it. But do you know the difference between authentication and authorization? Do you know whether user A can read user B's data? Do you know what your database exposes to the internet?

### You are also not hypothetical

In 2025, a researcher found that apps generated by Lovable often shipped without Supabase row-level security. The resulting CVE (CVE-2025-48757) covered 303 vulnerable endpoints across **170 of 1,645** apps scanned.

In September 2026, UpGuard went bigger. They found **16,326** Supabase databases exposing readable tables to the internet, and **55.8%** of them showed indicators of personal information. The root cause: tables created through Supabase's API, "which is how coding agents interact with Supabase, do not enable RLS by default." Supabase enables RLS by default only for tables created in its dashboard. The agent used the API, the dev never opened the dashboard, and nobody turned the lock on.

Veracode's October 2026 benchmark says things are improving, but 38% of AI coding tasks still produce vulnerable code without security-specific guidance. The Georgia Tech Vibe Security Radar counted 74 confirmed AI-linked CVEs through March 2026, rising from 6 in January to 35 in March.

To be fair to you: humans have been writing SQL injection and broken access control for twenty-five years. AI didn't invent insecure software. It just made it possible to produce and deploy insecure software at a speed and scale that wasn't possible before.

Here are five patterns I keep running into. None of them is exotic. Every one of them *works* in the demo, and that's exactly the problem.

### 1. Fixing CORS

The browser throws a CORS error. The agent, eager to make the red text go away, does this:

```js
app.use(cors({ origin: true, credentials: true }));
```

`origin: true` tells the `cors` middleware to reflect back *whatever* `Origin` the request sends. With `credentials: true`, the browser will let any page on the internet send authenticated requests and *read the responses*. Browsers refuse `Access-Control-Allow-Origin: *` together with credentials, which is precisely why agents reach for origin reflection instead. It's the shape that makes the error disappear.

Whether this is exploitable depends on one more thing the Slop Dev also tends to "fix": cookies. Modern browsers default cookies to `SameSite=Lax`, which keeps them off cross-site `fetch` calls. But the moment the frontend and API live on different sites, login breaks, and the agent's next fix is:

```js
res.cookie("session", token, { httpOnly: true, secure: true, sameSite: "none" });
```

Now the chain is complete. Any page a logged-in user visits can do this:

```js
const r = await fetch("https://api.victim-app.com/api/me", { credentials: "include" });
exfil(await r.json());
```

(If your auth is a bearer token in `localStorage` instead of a cookie, a CORS misconfiguration alone doesn't leak it, because the attacker's page can't attach the header. That's the kind of nuance worth understanding before you decide something is or isn't a vulnerability.)

If you think this is a beginner mistake only Slop Devs make: one link in Orange Tsai's Pwn2Own Edge chain was a CORS misconfiguration on a Microsoft endpoint that returned the signed-in user's email to a credentialed `fetch()` from any site. It's one of the most common bugs on the web, and it only takes one.

The "fixed" allowlists are often just as bad:

```js
origin.endsWith("victim-app.com")          // matches https://evilvictim-app.com
origin.includes("victim-app.com")          // matches https://victim-app.com.attacker.net
/^https:\/\/.*\.victim-app\.com$/.test(o)  // fine, until someone adds "null" to the list
```

That last one matters because sandboxed iframes and some redirects send `Origin: null`, and "allow null" shows up in a surprising number of configs. Do an exact match against a fixed set:

```js
const ALLOWED = new Set(["https://app.victim-app.com"]);
app.use(cors({
  origin: (origin, cb) => cb(null, origin !== undefined && ALLOWED.has(origin)),
  credentials: true,
}));
```

CORS is not a security feature you disable to make things work. It's the browser *relaxing* the same-origin policy on your behalf, and you should relax it as little as possible.

### 2. RLS is on, and you're still leaking

Let's say you read the UpGuard report and turned row-level security on. Good. Here's the policy the agent wrote:

```sql
alter table public.profiles enable row level security;

create policy "profiles are viewable" on public.profiles
  for select using (true);

create policy "users update own profile" on public.profiles
  for update using (auth.uid() = id);
```

Three problems, in increasing order of subtlety.

**`using (true)` is RLS turned off with extra steps.** The anon key in your frontend bundle is public by design, so "viewable" here means viewable by the entire internet: emails, phone numbers, whatever else lives in that row.

**RLS is row-level, not column-level.** The update policy correctly stops me from editing *your* row. But if `profiles` has a `role`, `plan` or `is_admin` column, nothing stops me from editing *mine*:

```js
await supabase.from("profiles").update({ role: "admin" }).eq("id", myId);
```

The row still satisfies `auth.uid() = id`, so Postgres happily accepts it. Privileges on individual columns need Postgres grants, not policies:

```sql
revoke update on public.profiles from anon, authenticated;
grant update (display_name, avatar_url) on public.profiles to authenticated;
```

Better still, keep authorization data out of user-writable tables altogether.

**Views quietly bypass RLS.** The agent builds a `public_leaderboard` view that joins `profiles`. Postgres views run with the permissions of their *owner* by default, which in Supabase is usually a privileged role, so the view ignores your carefully written policies and is exposed through the API like any other relation. On Postgres 15+ create it `with (security_invoker = true)`, or keep it out of the exposed schema.

And please check that the `service_role` key never ends up in a client bundle or a `NEXT_PUBLIC_` variable. That key bypasses RLS entirely.

### 3. The JWT that was never verified

Ask an agent for "auth middleware" in a hurry and sometimes you get this:

```js
function auth(req, res, next) {
  const token = req.headers.authorization?.split(" ")[1];
  req.user = jwt.decode(token);            // decodes. does not verify.
  if (!req.user) return res.sendStatus(401);
  next();
}
```

`jwt.decode` base64-decodes the payload and checks nothing. Anyone can mint `{"sub": "1", "role": "admin"}` with any signature, or no signature, and walk in. It passes every happy-path test, because real tokens decode just fine.

The "verified" version is often only slightly better:

```js
jwt.verify(token, process.env.JWT_SECRET || "secret");
```

That fallback is a tutorial artifact. The day `JWT_SECRET` fails to load in production, your signing key becomes the word `secret`, and every token on the internet signed with it is valid. Fail closed instead: refuse to boot without the secret, pin the algorithm (`{ algorithms: ["HS256"] }`), and check `exp`, `iss` and `aud`.

### 4. The link preview that read your cloud credentials

"Add link previews like Slack." The agent writes:

```js
app.get("/api/preview", async (req, res) => {
  const html = await (await fetch(req.query.url)).text();
  res.json(extractOpenGraph(html));
});
```

That's a server-side request forgery primitive: your server will fetch anything I ask it to, from *inside* your network. On a cloud VM, the first thing anyone tries is the instance metadata service at `169.254.169.254`, which on misconfigured instances hands out the temporary credentials of the attached IAM role. The FBI's ARTEX advisory lists exactly this technique, "Unsecured Credentials: Cloud Instance Metadata API" (T1552.005), in the privilege-escalation stage of the activity it observed. MITRE files it under credential access, which is the honest description: the attacker isn't escalating anything, they're just reading the keys you left on the table.

Blocklisting `169.254.169.254` doesn't fix it. Decimal IPs, IPv6 forms, redirects and DNS rebinding all get around naive string checks. The real fixes are layered:

- Require IMDSv2 (session tokens) on every instance, so a simple GET can't read metadata.
- Resolve the hostname yourself, reject private, loopback and link-local ranges, then connect to *that* IP. Disable redirects or re-check every hop.
- Better: run fetchers in an isolated network segment with egress-only internet access and no route to internal services.

OWASP 2025 folded SSRF into A01 Broken Access Control, which is the right way to think about it: your server is being used to access things the caller isn't allowed to reach.

### 5. The feature that takes over the user's mailbox

You wanted to "send a welcome email from the user's account" or "read their calendar to suggest meeting times." The agent wired up OAuth, and because broad permissions make the errors go away, it asked for the broadest mail scopes available, plus offline access so it never has to ask again.

Now walk the chain:

1. Your app holds long-lived refresh tokens that can read, send and delete every email your users have.
2. They're stored in a `user_integrations` table, in plaintext, because encrypting them wasn't part of the prompt.
3. That table was created through the API by the agent. See pattern 2.
4. The OAuth callback doesn't validate a `state` parameter, so an attacker can complete *their* authorization flow in *your* user's session and link accounts they control.

You built a mailbox-takeover service to send a welcome email. Request the narrowest scope that does the job. Encrypt tokens at rest with a key that doesn't live in the same database. Validate `state` (and use PKCE). And honestly ask whether you need the user's mailbox at all, or just a transactional email provider.

### Do you know what CIA stands for?

Not the agency. The three things you're promising your users, whether you know it or not:

- **Confidentiality.** Only authorized people see the data. `using (true)`, reflected CORS and unverified JWTs all break it.
- **Integrity.** Data can't be changed by people who shouldn't change it. A user promoting themselves to admin by updating their own `role` column breaks it. So does a checkout that trusts the `price` coming from the browser.
- **Availability.** The service is there when legitimate users need it. If one script hammering your login endpoint takes you down, you've broken it.

Then there's the **OWASP Top 10 (2025)**. You don't have to memorize it, but read it once:

| Pattern | OWASP Top 10:2025 |
|---|---|
| 1. Reflected CORS | A02 Misconfiguration |
| 2. Leaky RLS | A01 Access Control |
| 3. Unverified JWT | A07 Authentication |
| 4. Link-preview SSRF | A01 Access Control |
| 5. Mailbox OAuth | A01 / A07 |

Notice where everything lands. The top of the list.

### Use the same tool to learn

The good news is that the tool that wrote the bug can help you understand it. Ask your agent to explain the security implications of your architecture. Ask it to review your auth flow against the OWASP Top 10. Give it security-focused instructions and guidelines to follow. Ask it *why* it chose an OAuth scope, *why* a table has no policy, *why* that cookie is `SameSite=None`.

Then verify its answers instead of trusting them. That's the whole job.

This goes beyond security. Your agent can design a database schema in seconds. Do you know why it chose those relationships? Will it scale? What happens when the data model changes six months from now? Knowing the fundamentals lets you *steer* your agent instead of just accepting what it hands you. Sometimes it'll cost you an hour learning normalization or access control. That's a good trade against weeks of redesign or a breach notification.

Sincerely,
Someone who will eventually be asked to pen-test your app

---

## Why I Wrote You Both the Same Letter

Here's the part I think the industry hasn't fully absorbed.

Slop Devs are producing an enormous new attack surface: small apps, internal tools, partner portals, side projects that became products, all built quickly and shipped with avoidable flaws. Slop Kiddies are producing an enormous new supply of low-skill, high-volume, AI-driven attackers.

These two groups are a perfect match. And this isn't just my hunch. Here's how the FBI describes where ARTEX does its best work:

> ARTEX excels at identifying and exploiting peripheral systems receiving less security attention than flagship applications, including partner and supplier portals, mobile backends, employee applications, sales-support systems, legacy services, third-party integrations, and applications created across different business units.

Read that list again. That's a description of the Slop Dev's output, and the FBI is naming it as the preferred target of AI-driven attack tooling. The full cycle, where more slop apps produce more slop attacks which drive more tooling, is still a hypothesis on my part. But both halves now have evidence behind them.

Talos was right that the Slop Kiddie's results are "substandard." But a substandard attacker doesn't need a kernel 0-day when your `profiles` table says `using (true)`.

---

## P.S. to the Defenders Stuck in the Middle

If you're on the blue side of this, you're now defending against machine-speed, high-volume, low-skill attackers *and* an exploding number of applications you may not even know exist. Three places I'd put the effort.

### 1. Hunt your own external attack surface before they do

Slop Kiddies don't start with your hardened flagship app. They start with whatever's exposed and forgotten. Inventory it from the outside, the way an attacker would:

- **Certificate Transparency** logs for every subdomain anyone ever issued a cert for, including the marketing team's forgotten prototype.
- **DNS and cloud inventories** across every account and business unit, not just the ones IT owns.
- **Internet scan data** for your own IP ranges: exposed admin panels, Kudu/SCM endpoints, backup consoles, hypervisors, databases. These are exactly the interfaces the FBI recommends restricting to trusted networks.
- **Frontend bundles.** The FBI's advisory lists passwords in SPA JavaScript bundles as an observed initial-access path. Scan your own built JS for keys and secrets, including any `service_role` key that wandered in.
- **Third-party exposure.** ConnectWise was a vendor's credential, not the victims'. Review OAuth app consents and multi-tenant permissions, and search by application ID rather than display name.

Then point AI at it yourself. The asymmetry only exists if defenders refuse to use the same tools. And while you're at it, alert on servers making unexpected calls to LLM APIs. The FBI lists that as a behavioural indicator of ARTEX activity.

### 2. Stop exposing internal services to the internet

If an internal app doesn't need to be on the public internet, it shouldn't be. Put it behind a **Zero Trust Network Access** layer, so identity and device posture are checked *before* a single packet reaches the application. This isn't just my preference. The FBI's ARTEX recommendations literally say:

> Move enterprise applications behind Zero Trust access solutions to eliminate external exposure where feasible.

An agent can't exploit a login page it can't reach. Pair that with governance on public IP allocation: nothing gets exposed directly to the internet without an architecture review.

### 3. Accept that the patch window is collapsing

The bug supply is exploding, and the exploit window is shrinking at the same time:

- OpenAI's kernel run produced 948 unique LPEs in one go. By the time the 10-day scan finished, 61 of them had *already* been patched upstream and 43 had staging patches, which OpenAI attributes to "other contributors." Other people were finding the same bugs at the same time.
- Anthropic is cutting its disclosure deadline from **90 to 30 days** for high and critical findings starting January 2027, because "a bug that one model can find is increasingly likely to be found by another."
- VulnCheck found **23.43%** of known-exploited vulnerabilities in 1H 2026 showed exploitation on or before the day the CVE was published.
- Rapid7 measured the median time from publication to CISA KEV listing dropping from **8.5 days to 5.0**.
- Google M-Trends 2026 (via Qualys) puts average time-to-exploit at **negative seven days**.

Keeping up with updates is genuinely hard and getting harder. It's still not optional. Measure patch latency for internet-facing assets in days, not quarters, and know which systems you *can't* patch quickly.

For those, one idea caught my attention. On November 23, 2026, Cisco and OpenAI launched **Shirudo** (Japanese for "shield"), an open-source project built on eBPF. AI agents take a known vulnerability, build a reproducer, write a targeted mitigation that runs inside the Linux kernel, test that it blocks the attack without breaking the service, and deploy it as a cryptographically signed "shield," with no reboot and no waiting for the vendor's patch. As Greg Brockman put it, "finding a bug today doesn't mean you can patch every system tomorrow."

It's early, and I'd want to understand the approval model and failure modes before trusting it in production. But if attackers get machine-speed exploitation, defenders need machine-speed *mitigation* that buys time until the real fix ships. Virtual patching isn't new. Virtual patching written, tested and deployed by agents in minutes is.

---

## Embrace It. Just Learn What You're Doing.

I don't want anyone to read this as "stop using AI." We're in one of the most exciting periods software has ever had. People who couldn't build before now can. Small teams can do what used to take whole companies. Researchers are finding bugs at a scale that would have been science fiction two years ago.

But accessibility shouldn't come at the expense of responsibility.

Slop Devs: learn your database, learn authentication vs authorization, read the OWASP Top 10, and use your agent to teach you, not just to type for you.

Slop Kiddies: learn how the systems you're poking actually work, practice somewhere you're authorized to, and learn to tell a real finding from AI-generated nonsense. Or don't, and become someone's case study.

You don't need to know everything. Nobody does. But you need to know enough to question what the model gives you.

**Embrace AI. Embrace vibe coding. Just don't forget to learn what you're doing.**

---

## References

**Systematic AI vulnerability research**
- OpenAI, [A thousand fewer paths to root](https://openai.com/index/a-thousand-fewer-paths-to-root/) (Nov 4, 2026)
- Anthropic Frontier Red Team, [GLM-5.3 and the spread of advanced cyber capabilities](https://www.anthropic.com/research/glm-5-3-and-the-spread-of-advanced-cyber-capabilities) (Sep 29, 2026)
- Orange Tsai (DEVCORE), [The Last Proof of Human Craft: Browser Full Chain](https://blog.orange.tw/posts/2026-10-the-last-proof-of-human-craft-browser-full-chain/) (Oct 28, 2026)
- NIST CAISI, [Assessment of Z.ai's GLM-5.3 cyber capabilities](https://www.nist.gov/news-events/news/2026/09/caisis-assessment-zais-glm-53-cyber-capabilities) (Sep 17, 2026)

**ARTEX and AI-driven intrusions**
- FBI, [FLASH-20261113-001: Threat Overview of ARTEX Autonomous Penetration Testing Framework](https://www.ic3.gov/CSA/2026/261113.pdf) (Nov 13, 2026)
- Microsoft, [Storm-0940 uses ARTEX agentic AI in ConnectWise supply chain compromise](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/) (Oct 21, 2026)
- CrowdStrike, [Unknown threat actor uses ARTEX to target South Korean finance](https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/) (Oct 7, 2026)
- Censys, [ARTEX: Agentic Asbestos](https://censys.com/blog/artex-agentic-asbestos/) (Nov 5, 2026)
- Korea JoongAng Daily, [Seven arrested for using generative AI to hack 90 organizations](https://koreajoongangdaily.com/korea/seven-arrested-for-using-generative-ai-to-hack-90-organizations/12938493) (Oct 26, 2026)
- BleepingComputer, [Former pentester used ARTEX AI to steal 8.2 million data records](https://www.bleepingcomputer.com/news/security/former-pentester-used-artex-ai-to-steal-82-million-data-records)
- Forbes, [FBI warns hackers are using ARTEX AI tool to automate cyberattacks](https://www.forbes.com/sites/larsdaniel/2026/11/24/fbi-warns-hackers-are-using-artex-ai-tool-to-automate-cyberattacks/) (Nov 24, 2026)

**Slop Kiddies in the wild, and the counter-evidence**
- Video: [Three ways to compromise a WordPress site](https://youtu.be/k9FiM8RuIkE)
- OALABS, [Captured logs reveal hackers using Claude and Codex to breach companies](https://research.openanalysis.net/claude/codex/hacking/ai%20hacking/llm/redteam/policy%20violation/2026/06/16/compromised-claude-hacking.html) (Jun 16, 2026)
- Cisco Talos, ["Keep going, bro. You've got this!" A data-driven look at how adversaries are weaponizing AI](https://blog.talosintelligence.com/keep-going-bro-youve-got-this-a-data-driven-look-at-how-adversaries-are-weaponizing-ai/) (Aug 4, 2026)
- Che et al., [Script Kiddie Uplift: Measuring Procedural Misuse Amplification in AI Agents](https://www.iclr.cc/virtual/2026/10016249) (ICLR 2026 workshop)
- Dark Reading, [AI slop isn't just for social media; it's ruining cyberattacks, too](https://www.darkreading.com/threat-intelligence/ai-slop-ruining-cyberattacks)

**Slop Devs**
- UpGuard, [Everything, everywhere: systemic data exposure in Supabase apps](https://www.upguard.com/labs/research/everything-everywhere-systemic-data-exposure-in-supabase-apps) (Sep 23, 2026)
- Cloud Security Alliance, [Vibe coding security debt: AI-generated vulnerabilities at scale](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-codegen-vulnerability-debt-20260406-csa/) (Apr 6, 2026)
- Veracode, [First meaningful gain in AI code security since 2025](https://veracode.com/press-release/veracode-finds-first-meaningful-gain-in-ai-code-security-since-2025-as-average-pass-rate-hits-62) (Oct 29, 2026)
- [OWASP Top 10:2025](https://owasp.org/Top10/2025/)

**Patch gap and mitigation**
- Anthropic, [Updating our coordinated vulnerability disclosure policy timelines](https://www.anthropic.com/research/coordinated-vulnerability-disclosure-timelines) (Nov 16, 2026)
- VulnCheck, [State of Exploitation 1H 2026](https://www.vulncheck.com/blog/state-of-exploitation-1h-2026) (Jul 28, 2026)
- Rapid7, [2026 Global Threat Landscape Report](https://www.rapid7.com/about/press-releases/rapid7-2026-global-threat-landscape-report-shows-exploited-high-and-critical-severity-vulnerabilities-surged-105-as-attack-timelines-collapsed) (Mar 18, 2026)
- Qualys via BleepingComputer, [Analysis of one billion CISA KEV remediation records](https://www.bleepingcomputer.com/news/security/analysis-of-one-billion-cisa-kev-remediation-records-exposes-limits-of-human-scale-security) (Apr 10, 2026)
- Cisco, [Cisco and OpenAI launch Shirudo](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2026/m11/cisco-and-openai-launch-shirudo-a-new-project-to-safeguard-agentic-ai.html) (Nov 23, 2026) · [GitHub](https://github.com/shirudo-dev/shirudo)
