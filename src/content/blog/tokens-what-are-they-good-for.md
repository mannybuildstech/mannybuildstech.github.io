---
title: 'Tokens, What are they good for?'
description: 'Going faster has a cost. More burn out, less understanding, uncertainty, loss of purpose.'
category: 'technology'
pubDate: 'Dec 5 2026'
---

# Tokens, What are they good for?
(written by human) 

Early in my career, there was an exciting new idea presented to our team, it had to be implemented quickly and we had an aggressive deadline. 
We worked day and night to get it done quickly, see this was in the early 2000s and we didn't have tokens to help us.

> Just documentation, stackoverflow, coffee, and long hours of ups and downs. 
>

Then; as we were finalizing the feature on the last day, we get hit with one of the worse things I developer likes to hear:  
**"We've decided to scrap this idea, but good job!".**

Needless to say it was frustrating. Why did I sacrifice so much?
We wasted time, energy, and money. 

*But why?*
I think leadership didn't have a clear evidence based direction. 
They dreamt up something fancy and overengineered that ultimately didn't need to be made.

When you learn about early startups, and people with grand ideas, of the first things you hear is: have you surveyed your target customers? have you analyzed the competition? How do you know someone would pay for it?

Companies grow, get a little success, and tend to forget about the fundamentals.

See that same time, money, and energy could have instead been used to:
- analyze user behavior to help set the priorities of the product
- conduct customer research
- create mockups, videos, presentations, and show potential clients

## A Brave New World
Now fast forward to 2026, and our engineering processes are being turned upside down. Agile came for Waterfall, and now agents are making question it all.

See I am using Github Copilot Desktop for almost everything I do at work, and there is a lot about it I enjoy.
Talking outloud iron man style, and having the computer run all kinds of investigations for me:
- Look at this log and find out why it crashed
- Can you find any previous tickets that match X behavior
- When was this line added and does it exist in our release branch?
- Create a script that does X every morning

However; I fear that the excitement brought forth by all these advancements is causing a lot of hubris and unscientific thinking. 
Phrases like "the cost of code has gone to zero" or "treating code as a black box" come to mind.

That story from my early days? Its a mistake still being made by lots of teams today. Yes they can code quicker.
But they can also choose to build the wrong thing, choose to spend tokens, time, and energy of everyone involved.

## Knowing Where You're Going
Going faster has a cost. More burn out, less understanding, uncertainty, loss of purpose. 

If we prioritize moving fast over understanding the problems our customers phase, 
companies risk spiraling down a hole they themselves are digging.

As an example let's imagine I point all of my coding agents to implement features and tests for all of the tickets written for next quarter and the one after that. Let's imagine I spend time setting up a 'software factory' to do so, lint rules, CI/CD, screenshot based verification, etc. etc.
Then next week I get a meeting with product management, and it turns out requirements changed significantly, or the feature was scrapped.
(this happens often)

Before rushing and hitting metal to the pedal we should instead pause, and direct our human minds and agents towards identifying WHAT to build and WHY, forming a hypothesis, confirming it with data, and setting a clear direction.

Otherwise we are like a car going 100MPH but spinning in circles, 
while someone at 20MPH can actually look around and follow their map.

Hopefully this visualization is useful. Here the car or "company" is expending "tokens" to move across the economy to find the 'gold' (product market fit, or new clientele). In this example, we're implementing features and services as fast as possible, and not taking time to gather evidence of where our target is hiding:
<picture>
  <source srcset="/images/changing-directions/full-speed-still.png" media="(prefers-reduced-motion: reduce)" />
  <img src="/images/changing-directions/full-speed.gif" alt="A car searches ten possible treasure locations without clues until its illustrative token budget runs out." />
</picture>

Now consider a different approach where we stop periodically and look around, 
reaching the destination with less churn, stress, cost, and burnout:

<picture>
  <source srcset="/images/changing-directions/gather-clues-still.png" media="(prefers-reduced-motion: reduce)" />
  <img src="/images/changing-directions/gather-clues.gif" alt="A car gathers clues to narrow ten possible treasure locations and reach the gold." />
</picture>


I'm tired of writing... in a followup post I'll go into why we must keep PRs human readable, and think more carefully about which tasks should be delegated to AI and which ones should not.

If you disagree with  anything in this post I'd love to hear from you. Email me at manuelucf@gmail.com.
