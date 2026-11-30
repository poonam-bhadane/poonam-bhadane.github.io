---
title: "Why I Built My Own Resume Tool"
description: "Free usage limits, logins, payment plans, and a nagging feeling that AI made my resume sound better than it is. So I built a small tool that does one honest job."
pubDate: 2026-11-30
tags: ["ResumeFit", "Job search", "Germany", "Resume"]
draft: false
---

I should say this first: ResumeFit has not got me an interview yet. I have now sent applications with it, and I'm waiting to see whether it makes any positive difference. I'm writing this now anyway, because the reasons I built it matter more to me than any result. I'll come back later and report how it went, whatever the outcome.

## What was wrong with what I had

Applying for a lot of jobs means asking the same question again and again. What does this post want that my resume doesn't say? I used to put that question to ChatGPT and Claude, and to a few websites that offer resume matching.

Three things bothered me.

The first was limits. I use the free versions of both assistants, so a long job post, a long resume and a few follow-up questions used up my allowance quickly.

The second was the websites. Almost all of them ask for a login, and the useful part sits behind a payment plan. I didn't want to hand over my resume, my email and my job search to a service just to learn which words I'm missing. I was tired of sharing my information.

The third is only a feeling, and I may be wrong. Even when I asked the assistants to be honest, they seemed to make my skills and my resume sound stronger than they are. I can't prove it. But if I don't trust the answer, the tool is no use to me.

## What I built

ResumeFit is a single web page. You paste a job post and your resume. It lists the skills the post asks for and shows which of them are on your resume and which are missing.

For every missing skill, I decide. Do I really have this? If yes, I tick the box and choose where it goes, either into my skills list or into a sentence in my summary that I can edit. If not, nothing happens. Everything it adds is highlighted, so I can read it once more before it goes into my resume.

I built ResumeFit for my own use, with the help of an AI assistant. The tool itself uses no AI when it runs: it matches words with fixed rules. It runs in the browser, so nothing is uploaded and no resume data is stored anywhere. There is no login, no payment plan and no usage limit. I also get the flexibility I wanted: it's my list of skills, and I can change it whenever I like.

## Why the matching uses no AI

This was my first attempt at building something like this, and I wanted to see how far the matching gets without AI. I had two questions. How much work does it take on my side to keep it up to date? And how limited is it without AI?

I don't have the full answer yet, but here is what I know so far.

The work is real. The tool knows about 80 skills. Each one is a line in a list, with its English and German spellings. If a job post asks for something that isn't on the list, the tool doesn't see it until I add it.

It compares words, not meaning. It can't tell someone who used Tableau for a week from someone who built a whole reporting setup in it. It doesn't rewrite anything for me either.

In return, I can read every rule. I can test it and explain why it gave a result. And I know it will never add a skill that I didn't confirm myself. For now, that trade feels fair. I'll judge it properly once I see what the applications bring.

## Why English and German

I'm applying for jobs in German as well, and so far most of my interviews came from German job posts. All but one, in fact.

In my experience, German job posts are direct and sincere, and I feel German recruiters reward honesty. That is what I want my resume to show, and it's what I wanted the tool to support. So it works in both languages. A German post that asks for DSGVO matches an English resume that says GDPR. A heading like "Von Vorteil" is read as a nice-to-have, and sections like "Über uns" are ignored.

## What applying has taught me so far

Every country has its own way of doing applications, and it matters to follow it. Every application is different, and so are recruiters. In my experience, recruiters in Europe are well prepared for the first round and know the job and what it demands. So it's worth understanding the culture before you go into an interview.

The other lesson is that team fit matters more than anything else. You can have all the right skills and still get a rejection.

Rejections are part of this, and each one has taught me something. I'm grateful for every conversation with a hiring manager and every chance to present my work, and it's still a learning process for me.

This is also why I'm careful about what a keyword tool can do. It can help my resume say what is true, in the words a post uses. It can't tell me whether I'd fit the team, and it can't replace a good conversation.

## Where it stands

ResumeFit is live and free to try: [open the tool](/resumefit/). Paste a job post and a resume, and nothing leaves your browser. Please read its limits before you trust any score. It's one signal, and recruiters read resumes too.

I'll write a follow-up once I know how the applications went, with what worked and what didn't.
