---
title: ATFRO Journal: An AI-Assisted Blogging Platform Built on Next.js | Sidhant Pande
url: https://sidhantpande.in/articles/atfro-journal-ai-blogging-platform.html
---

CASE STUDY • ATFRO PRODUCT

# ATFRO Journal: AI-Assisted Publishing.

How a founder-notes and company-updates blog became a full editorial platform, with AI moderation, generated SEO metadata and a threaded discussion system.

## What It Is

**ATFRO Journal** is a full-stack editorial platform for founder notes, ecosystem stories, company updates, technical insights and growth playbooks. It combines a polished writing experience with AI-assisted moderation, SEO generation and modern publishing workflows.

## Three Jobs: Write, Moderate, Engage

The platform covers the whole life of a post:
- **Write.** A TipTap-based WYSIWYG editor with Markdown shortcuts, and public author profiles that list published articles.
- **Moderate and optimise.** OpenAI screens posts before publication. GPT-4o writes the meta title, description and keywords. An admin dashboard lets people review content the AI flagged.
- **Engage.** Reddit-style threaded comments, like, dislike and heart reactions with optimistic updates, full-text search across titles, content and generated keywords, and silent view tracking with dashboard statistics.

![Diagram of ATFRO Journal features: write, moderate and optimise, engage](../img/blog/atfro-journal-features.webp)

What ATFRO Journal does for a post, from writing to engagement.

## Why AI Moderation and SEO Generation

A company blog that anyone can write on needs a gate, and a blog that wants readers needs good metadata on every post. Doing both by hand does not scale. Letting a model do the first pass, with a human admin review for flagged posts, keeps quality up without slowing authors down.

## Technology

Next.js 16, TypeScript 5, PostgreSQL 15 and Prisma 7, with OpenAI GPT-4o for moderation and SEO. Tailwind CSS v4 gives the spacious, light-themed design. The project is Docker-ready for deployment.

## A Sibling Project

The same ecosystem includes [the ATFRO Social Media Dashboard](atfro-studio-social-dashboard.html) for YouTube creators, and the company blog thinking in [scaling ATFRO's decentralized creator economy](scaling-atfro-decentralized-creator-economy.html).

## Keep Reading
- [ATFRO Studio social dashboard](atfro-studio-social-dashboard.html)
- [Scaling ATFRO's creator economy](scaling-atfro-decentralized-creator-economy.html)
- [Wrytoo: a storytelling platform](wrytoo-storytelling-platform.html)

 [← Return to Writing](../blog.html)

### Project
- **Type:** Editorial platform
- **Built by:** ATFRO
- **Status:** Private repository

### Stack
- **App:** Next.js 16, TypeScript
- **Data:** PostgreSQL, Prisma
- **AI:** OpenAI GPT-4o

### Official Links

[ATFRO](https://atfro.com/)[All projects](../projects.html)
