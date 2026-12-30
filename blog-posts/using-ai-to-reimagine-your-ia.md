---
layout: page
title: Using AI to reimagine your IA
permalink: /blog-posts/using-ai-to-reimagine-your-ia/
redirect_from:
  - /projects/using-ai-to-reimagine-your-ia/
---

# Using AI to reimagine your IA

Have you ever tried to convince someone to do something difficult that you know would be beneficial to them in the long run? What proof did you have? How much time did it take? What made them say, “Okay, let's do it!”

Welcome to the life of a technical writer: where we’re championing better documentation, one team at a time! I recently had the challenge of convincing several engineering teams to re-organize their documentation structure (aka the _information architecture_ or _IA_). Similar to refactoring code, refactoring your doc’s information architecture can be stressful, time-consuming, and, let's be honest, a bit boring. Most engineers would rather work on something more exciting. However, I believe the benefits of refactoring your IA outweigh the negatives (the stress, the eye-rolling, you name it). But just like refactored code, a well-structured doc set is easier to navigate, maintain, and build on. Readers find answers faster and engineers field fewer repeat questions.

But, what if I were to tell you that I was able to minimize the downsides of refactoring the IA? In this story, I’ll tell you about how I cracked the code, so to speak, on getting buy-in from engineering teams. I’ll explain how I was able to convince them by showing the issues with their current IA, proposing better options, and then implementing these changes.

But first…

## What is information architecture and why is it important?

In the context of technical writing, information architecture (IA) is the way in which documentation is organized to make content findable and discoverable for both readers and writers. A predictable IA helps readers know exactly where to go and find information quickly. And for writers, a strong IA allows for them to contribute easily by knowing exactly where their new content should be published. It’s like having a perfect map for your little docs city.

Now for an analogy: Imagine you’re planning to cook pasta for dinner and you walk into a grocery store. Ideally, the grocery store has aisles with different categories labeled overhead so you have an idea of where to go to get your ingredients. You head straight to the **dry goods** section to grab a box of **spaghetti** and, right next to it, you grab some **canned tomatoes**. Next, it’s time to find some good cheese, so you head over to the **dairy** section, expecting to find your **parmesan**. You discover some **mascarpone** next to the parmesan, so you decide to incorporate that into your dish as well. Finally, it’s time to visit the **produce** section to purchase some **garlic**. 

Let's take a look at some examples side-by-side:

![IA comparison](/images/ia-comparison.png)

Which grocery store would you prefer to shop at? In Store A, the store has logical categories, intuitive groupings, and a manageable hierarchy. Whereas Store B has duplicate, confusing, and overlapping categories. And finally, Store C has too many options nested in sub-categories, forcing you to get lost in the aisles. As a shopper in Store A, I’d be able to grab my groceries quickly and move on with my day. And as a grocery store worker in Store A, I know exactly where to stock items and where to point customers when they’re looking for an item. 

Now swap the groceries for docs. Your readers are the shoppers, your engineers are the workers stocking the shelves, and unfortunately, a lot of documentation looks like Store B or Store C.

## The problem

As a technical writer, I work on documentation that typically follows the [docs-as-code](https://www.writethedocs.org/guide/docs-as-code/) philosophy. I work on docs that sit alongside the codebase, making it easier for engineers to update the docs whenever they update the code. However, when the docs aren’t organized in an intuitive way, it becomes very difficult for engineers to contribute, which means they likely won’t contribute. Therefore, readers don’t get the updated docs that they need.

My job is to make the docs process as frictionless as possible for engineers. When I approach a team about refactoring their IA, I typically hear a collective groan and pushback because teams are swamped with other work. Over time, I’ve learned that the best way to get buy-in from a team is to show proof that there’s an issue and propose a solution.

## The solution

Like most (if not all) companies these days, I’m leveraging AI to help me come up with creative solutions for mundane tasks. As an active user of Claude Code, I decided to create an agentic workflow that would kick off an analysis of the IA for a set of documentation, provide feedback, and propose different options to improve the IA. This would all be viewable as a report and I would use it as proof and talking points to explain to a team how their documentation could be improved. 

### The fingerprint and rating scale

I decided to take a “fingerprint” of each document to save on time and precious tokens. Because we’re not doing an analysis of the documentation itself, we don’t need to read each piece of content. The agent scans each page for its title, headers, last updated date, content type, and main concepts, along with the first paragraph or a short summary.

After each document is fingerprinted, it’s time to begin the analysis. Being a technical writer for over a decade has its advantages. Because I’ve worked and reworked the IA of many, many different documentation sets, I know what to look out for. I decided that the agent must rate the IA based on the following **seven dimensions**:

- **Cognitive load** (loosely inspired by the 7 ± 2 rule, also known as _Miller's Law_)
  - Evaluates how many categories, subcategories, and navigation options there are.
- **Findability and discoverability**
  - Evaluates how easily readers can locate relevant information and whether cross-linking and references are available to help readers find what they need.
- **Content types** (using the Diátaxis framework)
  - Evaluates whether guides are organized around distinct reader needs using the Diátaxis framework (e.g. distinguishing a how-to guide from an explanation guide).
- **Duplicate categories and topics**
  - Identifies redundant categories, overlapping topics, and duplicate documentation.
- **Titles, headings, and labeling**
  - Evaluates whether titles and headings accurately communicate what readers will find as well as checking to see if naming conventions are consistent across docs.
- **Information hierarchy and depth**
  - Evaluates how information is nested and grouped across the documentation.
- **Content relationships and contextual navigation**
  - Evaluates how individual guides relate to one another.

For each dimension, the agent flags issues as significant, moderate, or minor, or no issues.
Seven dimensions make for a lot of feedback, and nobody wants to read a wall of text. I needed something visual that I could talk through with a team.

## The report

I wanted the report to be a shareable link that required minimal setup. Because I worked for a company that built websites, I thought, why not automatically generate a report as a website? And voilà, I was able to configure the agent to automatically generate the report as an internal Squarespace website so that it could be shared with any team. It was one page and had interactive elements (such as tabs and drop-downs). The report had the following sections: 

- **Overall scorecard** — Shows a snapshot of the health of your IA. The issues are grouped together as Significant issues (red), Moderate issues (yellow), Minor issues (blue), and No issues (green). If anything, this would catch the attention of teams to quickly see how well (or poorly) their documentation was structured.
- **Proposed IA options** — This section presents three new ways to organize your existing documentation. Each tab shows the option as an ASCII tree, so you can see the new structure at a glance, along with the agent's reasoning for organizing the docs that way. You can iterate on these options if you want to add a new section or rename one.
- **Quick fixes** — This section highlights small, quick fixes that would help your readers and contributors. If you can’t commit to a full restructure just yet, this is a great section to create tickets and put in the backlog for your team to work on when time allows.
- **Reference** — Shows your current IA structure so that you can refresh your memory and compare it to the _Proposed IA options_ above in the report.

So, did it work?

## The outcome

Teams **loved** the analysis and the report: the proposed IA options as an ASCII tree were extremely helpful and being able to share a link with others was simple. One team in particular was enthusiastic about the _Quick fixes_ section because even though they didn’t have time for a full revamp of their IA, they could at least fix a few small issues that they weren’t even aware of. 

Of the eight engineering teams I approached, seven revamped their IA after I met with them to discuss the analysis. Some teams implemented the changes themselves, while others asked me to go ahead and make the changes.

With results like this, you might wonder if the agent could do the whole job? Not quite. Through this entire process, I learned that technical writers are still heavily involved when it comes to restructuring the information architecture of a documentation set. While agents have certainly improved this process by speeding up the analysis and proposal parts, there’s still a lot of human work involved. Technical writers are still needed to:

- Interview readers to fully understand their mindset and frustrations with the current set of docs
- Initiate IA discussions with the doc owners
- Move along the decision making process
- Iterate on the _Proposed IA options_ if the team wants something different
- Implement these IA changes when decisions are made

So, what made teams finally say, "Okay, let's do it!"? It wasn't the agent telling them what to do. It was seeing the problem for themselves, along with a way to fix it. The agent built the analysis and the map, but it still takes a technical writer to get it all done.



