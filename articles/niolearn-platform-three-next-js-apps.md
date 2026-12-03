---
title: NioLearn's Platform: Three Next.js Apps on Hostinger | Sidhant Pande
url: https://sidhantpande.in/articles/niolearn-platform-three-next-js-apps.html
---

CASE STUDY • NIOLEARN

# NioLearn's Platform: Three Apps, One Stack.

NioLearn guides students through admissions to next-generation tech colleges. Here is how its web platform is organised and deployed.

## What NioLearn Is

[NioLearn](https://niolearn.com) offers admissions guidance and live entrance preparation cohorts for students aiming at India's next-generation tech colleges. I am co-founder and head of business there. Read the story in [why we are building NioLearn](why-we-are-building-niolearn.html).

![Home page of niolearn.com showing admissions guidance for tech colleges](../img/blog/niolearn-admissions-platform-home.webp)

The NioLearn home page.

## Three Applications

The platform is not one big app. It is three standalone Next.js applications, each on its own subdomain:
- **niolearn.com** is the main public site.
- **colleges.niolearn.com** is the colleges portal.
- **admin.niolearn.com** is the admin console.

![Diagram of the three NioLearn Next.js applications and their Hostinger deployment settings](../img/blog/niolearn-platform-apps.webp)

The three applications and their shared deployment settings.

## Why Split Them

Separate apps mean separate deploys. A change to the admin console cannot break the public site. Each app has its own dependencies, build and release schedule, and each can be given different access rules.

## Deployment on Hostinger

All three share the same documented settings: the Next.js framework preset, the repository root as the root directory, Node.js 22, npm as the package manager with npm ci for installs, npm run build to build and npm start to run, with output in .next.

## A Hosting Detail Worth Knowing

The main site builds with Webpack and a portable SWC WebAssembly package. Hostinger's current Linux image does not provide the glibc version the native Next.js compiler needs, so the WebAssembly build is the way around it. If you deploy Next.js to shared hosting, check this before you debug anything else.

## What I Took From It

Small, separate apps are easier to ship and easier to hand over. Writing the deployment settings into each README means anyone on the team can redeploy without asking.

## Keep Reading
- [Why we are building NioLearn](why-we-are-building-niolearn.html)
- [The ATFRO transformation framework](atfro-transformation-framework.html)
- [All projects](../projects.html)

 [← Return to Writing](../blog.html)

### Project
- **Type:** Education platform
- **Apps:** Main site, admin, colleges
- **Hosting:** Hostinger

### Stack
- **App:** Next.js
- **Runtime:** Node.js 22

### Official Links

[niolearn.com](https://niolearn.com)[All projects](../projects.html)
