+++
title = "Deploying This Site"
date = "2026-12-04T17:56:15-05:00"
description = "Reflections and lessons learned while deploying this site using Hugo and Cloudflare Workers."
tags = ["hugo", "cloudflare", "deployment"]
keywords = ["hugo", "cloudflare workers", "static site"]
showFullContent = false
readingTime = true
hideComments = false
+++

I'm not a huge fan of geeking out over a specific piece of tech.
So the purpose of this post isn't about the specific tools I used, but more about the problems I ran into and how they were overcome.
Let's start from the initial problem.

## Deciding on a name

I needed a domain.
If I wanted this project to live on the internet,
I was going to need a public domain.
`whitemars` was my given username in elementary school.
I liked it and it's stuck for me.
In my gaming days, I would use it as my tag.
And it became my namespace in GitHub too.
So it felt right that I should own a domain with whitemars as well.
Deciding on a `.dev` top-level domain was due to affordability
and the fact that it was best available.
I also have some PKI experience and I like that to host a site with a `.dev` domain you have to use TLS.

## Obtaining the domain

I purchased the domain with Cloudflare.
I have always heard positive feedback about Cloudflare.
I remember using a nice tool cfssl in the past
and thought it was cool that there was an open source
PKI tool that I used in some small development projects.
Cloudflare was also the suggested vendor due to them not charging an additional fee for the domain purchase.

It was easy to create an account.
And purchasing the domain name was low-friction.
There was also this helpful tool to help see the availability of domain options with the name I wanted.
Selected "Add domain", picked my domain, configured with auto-renew, supplied my credit card and there you have it.
I own a domain.

On to the next problem.
Where will I host my project?

## Creating a GitHub project

Remember, one of my goals is to learn in public.
The de facto home for most projects is the popular code forge GitHub.

I'm a frequent GitHub visitor and already have a [space](https://github.com/whitemars) there.
Not that I plan on collaborating with anyone else for this project but I find it helpful to have the project hosted there.
And with learning in public, I'm happy to show how I work.
So you can find the project that deploys this site [here](https://github.com/whitemars/whitemars.dev).

Now that I have a spot for my code,
what framework will I use to build the site?

## Picking Hugo

I like Golang as a programming language due to its simplicity and newness.
I knew I wanted a static site and I was going to need a
[static site generator](https://en.wikipedia.org/wiki/Static_site_generator)
The quickest route to this seemed to be just to use Hugo
to generate the site.
I've had some exposure to Hugo and leaned towards something more familiar to start with.

Went to [Hugo](https://gohugo.io) and browsed the themes that I could use.
Decided to go with the [terminal](https://github.com/panr/hugo-theme-terminal) because I like retro themes and to be honest it just seemed like a fun theme.
We'll see how long I keep this.

Now on to more important things to me.
Where was I going to host this?

## Deploying to Cloudflare

Hugo has a nice command-line interface that allows you to
preview your site on localhost:1313.
But if I want to learn in public I'm going to need to serve this site off the localhost.
That was the point of buying the domain.
And that takes us back to Cloudflare.
I wanted to explore what Cloudflare had to offer for hosting.
And research helped me learn that Cloudflare has a pretty generous free tier, which who doesn't like to hear that?
Probably the most confusing part of this was understanding which feature of Cloudflare I was going to use.
I saw Workers and Pages.
I finally figured out Workers is what Cloudflare recommends and is even encouraging people to migrate from Pages.

With [Workers](https://developers.cloudflare.com/workers/), they allow static sites for free and don't
start charging unless you have a ton of visitors, build a ton or have a ton of files.
All things that I highly doubt I will be reaching any time soon to worry about it.
And if I do hit those numbers, I would be happy to consider paying for this service.
I think I'm safe for now.

There was a decision as to how I would deploy.
I had the traditional option of having a continuous
integration pipeline job building and pushing the site.
To do that I would use Github Actions and a Cloudflare
API key with some yaml and bash.
But since I was using Cloudflare Workers, there was another option.
Workers offered the ability to add my GitHub repository as an application that can be deployed directly to the Worker.
I then could route to my domain.
All available to me with native Cloudflare integrations.
I honestly found that pretty cool and decided to go this route.

I'm a sucker for platforms that make it easy to deploy.
I'm into software infrastructure and I could have deployed this with infrastructure-as-code but when someone offers to do the heavy lifting for you, you gotta consider the offer.
And my desire to have the website out there as soon as possible helped make the decision to just use the platform.

I'd love to build something like that though.
I'll have to explore that Cloudflare Worker GitHub integration more and maybe I'll write something on that later.

## Conclusion

Deploying this site took a couple hours.
I wish I had done this earlier.
But I'm happy I have this now and I can build from here. 
