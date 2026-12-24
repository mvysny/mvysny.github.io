---
layout: post
title: The World Has Changed
date: 2026-12-24 10:06:34 +0200
---

I used IDE to do coding for 30 years: TurboPascal, Eclipse, NetBeans, Intellij IDEA,
briefly LazyVim. I developed on "bare metal" most of my life; recently I've started coding in VMs,
mostly to protect my privacy against third-party project build systems and countless of jar files which we basically pray that do not contain anything nasty.
This year, I haven't started IDEA at all; all I'm using my IDE for (VSCode) is to view markdown files.

In 2026, the world of coding has changed completely.

# The Biggest Revolution Of Coding And Learning

I don't code anymore. It took me time to swallow this pill, but now I'm fine with that: I've written enough for loops for 30 years, to bloody know how a next one is going to look like. I love creating things and coding for fun and
I can continue doing that; I hate debugging customer's Spring and I'll happily leave that to the AI.

Anthropic Claude Opus 4.x was slightly dumb; Opus 5.0 was chatty as hell; Opus 5.5 codes better than me.
A sound simple architecture brainstormed with Fable, then the code implemented by Opus 5.5, and
you have anything you want in a snap of a finger.
The AI is a walking talking coding encyclopedia of facts I can never hope to amass in my tiny brain.

It's a humbling realization, and it's a life lesson that must be experienced and accepted. Because it's one that will free you: accepting your limitations and not trying to pointlessly compete in a futile attempt to know everything, means accepting the AI as a partner: it allows you to realize that you have
a patient tutor at your fingertips that knows everything and is willing to patiently explain a topic from many different angles until you get it. Not static like an article - the knowledge shapeshifts around your way of learning until you get it. This is incredible, amazing, wonderful learning tool that wasn't here in 2025.

## The Coding Limitation Is You

Given that you have the capacity to read the code in a code review.

I do not. Lately, I realized I'm just
scrolling the code around - kinda checking that the classes and methods are well named and make sense, but the code matters little. Which made me realize that
the high-level OOP or FP principles are still worth checking and worth reviewing, and so a choice of
programming language still matters I think.

Orca's vision is that you won't even review the code, because it doesn't pack any IDE, which you need for a meaningful code review. I'm not fully there yet: I agree that reviewing the code is pointless, but I think reviewing the architecture, classes, method names, that still makes sense. And maybe not. 2027 could be even wilder. Nobody knows.

# Running Vibe-Coded Software That's Too Fresh

In the world of old, I could rely on running open-source software next to my private photos:
the software has been through endless iterations of bug fixes and code reviews;
given enough eyeballs, all bugs are shallow, right?

Wellm that statement is slightly inaccurate. Given enough eyeballs *and time*, all bugs are shallow.
We don't have the time anymore. Today's IDEs (or ADEs - Agentic Development Environments) we're using (Orca, Horda, Herdr) didn't exist
9 months ago; now today they're more complex and popular than IDEA. No human had any time to review it; and I'm not completely sure to fully trust AI reviews.

But today's race isn't about privacy - the race in 2026 is about grabbing the biggest
pie of the user base. And so Orca may be OSS, what's the value of that anymore? Tomorrow the code base could be completely rewritten by AI for all I know,
and today's code review may be obsolete by tomorrow.
OSS's value was that a human took precious years out of
his life to give us a product of his experience; AI can do that in seconds, and I am not sure to trust that yet: I trust the knowledge, but not the experience and the choices of the agent just yet.

Similarly Herdr: herdr-core looks amazing but
it's meant to be accessed via SSH by Herdr Desktop/Herdr Mobile; if you're giving those apps
your main SSH account with all of your data, you're relying on "We'll ssh to your machine and only run hc, pinky swear!"

I'm willing to run that kind of a software in VM, sandbox, remotely, or under heavily restricted single-purpose user *only*.

# Security

Flatpak is an amazing sandbox and a distribution platform at the same time. You don't have to pollute your OS with
vibe shit on your precious bare metal: the app will carry its shit with it in the Flatpak image.
And you don't have to give the app access to your e-mails or photos or banking - Flatpak will
erect a sandbox around the app, allowing it to access only hand-selected files, if any.

Basically, the development landscape in 2026 is as follows:

1. Your bare metal, with a handful of carefully selected apps that have been around for ages and rarely change
2. Flatpak or other kind of sandbox, for anything else
3. VM for development; frontier models are reasonably resistant to prompt injections, but smaller
   models are not - perhaps additional podman container around your Qwen4 running in OpenCode

And you can develop completely remotely: the ADE client (which could be a bloody tmux-over-ssh) only requires a thin stream of characters from
your Claude CLI running in a VM, and today's networks
are more than capable to handle that. So, you no longer need beefy machine for development; or rather, you need
a beefly Linux server with a bunch of VMs (with [virtui](https://github.com/mvysny/virtui/) to manage VM memory), and a thin 15" terminal with nice screen and lovely keyboard.

This is where iOS/iPadOS/Android shows its strength: those OSes were built from the ground up around the idea that
all apps are strictly isolated from the rest of the OS,
no exceptions. Crazily, the best client for ADE in the future could be a bloody iPad with a physical keyboard.
Flatpak can re-create that kind of environment on Linux. On Macs, Gatekeeper and notarization is mandatory only for AppStore apps - for DMGs it's optional and it's often turned off. On Windows: using Windows and expecting privacy, no, can't say that with a straight face :-D

## Security Of A LLM

Basically coding harness is by essence a security nightmare: it immediately introduces [trifecta](https://mvysny.github.io/llm-trifecta/) in order to be useful, and so it is impossible to structurally contain the LLM in the harness process itself.
A container or a VM with no provate data of yours is a bare minimum to run coding harness.

Frontier models are reasonably resistent to prompt injection: even though there's no 100% solution since LLMs are all about probability, in practice they're reasonably usable. Small models are not. Given chance,
OpenCode will leak your ssh keys. Do not give it that chance: control it from outside, prepare a worktree for it, run it, spin it in a container; after it's done, code-review the PR and merge; the container needs no GitHub access at all.

This is a huge topic and I do not dare to give any advices here just yet.

# No Conclusion - The Only Constant Is A Change Itself

2025 is an end of an era, 2026 is a beginning of new era of free code and apps; but you should literally read that as "free love" - perhaps pleasant but potentially followed by AIDS. I truly believe that security is more important than ever. The AI revolution is scary, amazing, potentially human-society-changing, crazy, ridiculous; and we get to experience it from the front seat `:popcorn:`

Human societies
have no time nor capacity to absorb this change -
we're looking at wild things happening at rapid pace; bankruptcies and new trillionaires; people being obsolete or unnecessary, or
the centre of consumerism; people turning to old structures (religion, monarchy) for comfort of closing your eyes to the future and choosing to live in the past. It could very well be a sound choice for keepin one's sanity. But a storm is coming; let's just
hope that the society that emerges is a peaceful one, and the change will be as peaceful as possible. People generally behaving calmly in the age of abundance gives me hope; the rest of the human history gives me little hope.
