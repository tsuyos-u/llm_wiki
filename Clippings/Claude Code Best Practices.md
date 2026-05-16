---
title: "Claude Code Best Practices"
source: "https://uxplanet.org/claude-code-best-practices-57fbc3d5d09e"
author:
  - "[[Nick Babich]]"
published: 2026-04-29
created: 2026-05-16
description: "Claude Code Best Practices 8 practical recommendations for making the most of Claude Code 1. Treat Claude Code like a junior-to-mid engineer One of the biggest mistakes when using Claude Code is …"
tags:
  - "clippings"
---
![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*rfqGZVxY8DIgsLy0ShMX1A.png)

## 8 practical recommendations for making the most of Claude Code

### 1\. Treat Claude Code like a junior-to-mid engineer

One of the biggest mistakes when using Claude Code is thinking about it as a tool that solves even the most complex problems with a single prompt. In reality, Claude is a very powerful tool, but it cannot read your mind and it works better with well-defined and routine tasks rather than abstract tasks.

Just like a junior-to-mid engineer, Claude Code:

- Executes well-defined tasks extremely well
- But fails when the context is vague or bloated

### 2\. Use CLAUDE.md as your control layer

`CLAUDE.md` is a file that contains project-specific instructions for Claude Code. For some reason, this is still one of the most underused levers for many Claude Code users.

To make the most of Claude Code, write `CLAUDE.md` that

- Define design system rules
- Specify code conventions
- Include do / don’t patterns
- Reference key files

I’ve shared practical tips for creating this markdown file here:

## [Comprehensive Guide to CLAUDE.md](https://uxplanet.org/comprehensive-guide-to-the-claude-md-8e60f860d9f9?source=post_page-----57fbc3d5d09e---------------------------------------)

### Everything you need to know about the CLAUDE.md file in Claude Code is covered in this guide: what CLAUDE.md is, the…

uxplanet.org

And if you’re using a design system, you should have a dedicated section for design system usage in the markdown file.

```hs
## Design System Rules
- Use spacing tokens from theme.ts
- Do NOT hardcode colors
- Use Button from /components/ui/button

## Code Standards
- TypeScript only
- Functional components
- No inline styles
```

For more recommendations on using design system with Claude Code, check the following guide:

## [AI and Design System](https://uxplanet.org/ai-and-design-system-3dab36a5cc50?source=post_page-----57fbc3d5d09e---------------------------------------)

### How to optimize your Figma design system for Claude Code

uxplanet.org

### 3\. Always start complex tasks with Plan Mode

When using Claude Code, don’t jump straight to execution (creating prototypes and writing code). Instead, invest in planning.

Claude Code has a dedicated mode for planning called Plan Mode

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*5Fv-7ZyuOd7YNMutHHX8fw.png)

Plan mode in Claude Code for IDE (Visual Studio Code).

and you should use it for:

- Feature development
- Refactoring
- Multi-step flows

This prevents Claude from rushing into bad code and forces structured thinking. The workflow that I practice looks like this:

1. *Ask for plan*
2. *Review & refine the plan*
3. *Approve*
4. *Execute*

If you’re working on a very complex feature, you should use *Ultraplan* feature that maximizes Claude Code planning capabilities (think of it as a supercharged Plan mode).

## [The Best Way To Plan Work With Claude Code](https://uxplanet.org/the-best-way-to-plan-work-with-claude-code-58e336a3b0ba?source=post_page-----57fbc3d5d09e---------------------------------------)

### /ultraplan for making the most of Claude Code

uxplanet.org

### 4\. Control context like a hawk

When working on a task, Claude Code creates a context for it. It analyses the information you provide and puts it together in a context window (aka “AI memory”). Both the quality of information and its amount (size of context) impact the output that Claude Code generates for you.

> Claude’s performance = quality of context / size of context

In other words, bad context = generic output, while *clean* context = sharp output.

Here are a few key rules you need to follow to keep the context clean:

- Avoid dumping entire repos into Claude Code context (they will take a large size of context window and, without moderation, will likely lead to weaker AI output)
- Keep CLAUDE.md clean. Reference files with instructions instead of providing instructions in the main file
```hs
For call to action buttons rules check @components/Button.md
```
- Use `/compact` to optimize data in current session and `/clear` to reset session context when switching tasks.

More practical recommendations for context window optimization:

## [Claude Code Context Window Optimization Best Practices](https://uxplanet.org/claude-code-context-window-optimization-best-practices-6f5f2e3d5931?source=post_page-----57fbc3d5d09e---------------------------------------)

### Managing context window is one of the most important yet often overlooked parts of the Claude Code experience. Context…

uxplanet.org

### 5\. Break work into atomic tasks

Yes, Claude can handle complex tasks. If you ask it to:

```hs
Build full auth system
```

It will do it for you. But the problem is that you will likely need to go through a lot of iterations to refine it. Many times, it’s possible to achieve better results when breaking the complex task into chunks.

For example, for auth system you can

1. Create login UI
2. Add validation
3. Connect API
4. Handle error states

Claude will perform significantly better on scoped tasks.

You should also avoid mixing multiple unrelated tasks in one take.

For example, if you ask Claude Code:

```hs
Fix these 2 bugs, improve UI, and optimize performance
```

What Claude will do is partially fix two bugs, likely ignore the UI improvement part and produce messy diffs.

Back to my analogy with junior-to-mid developer. This is equivalent to giving a junior dev 3 tickets and expecting clean output in one go.

### 6\. Use Skills for repeatable workflows

Skills are reusable AI playbooks. Either you or Claude triggers the skill when it needs to complete a particular task.

Examples of skills are:

- `design-system-audit`
- `component-generator`
- `ux-critique`
- `accessibility-check`

There are two key principles you need to remember when crafting a skill:

- ONE skill is for ONE job
- Skill should have a clear input/output

I’ve shared a guide for creating new design skills here:

## [Claude Skills for Product Designers](https://uxplanet.org/claude-skills-for-product-designers-a453a7a8faa7?source=post_page-----57fbc3d5d09e---------------------------------------)

### How to create your first Claude Skill

uxplanet.org

And recently, Claude Code got a meta skill that allows you to craft your own skills with ease:

## [Claude Skills 2.0 for Product Designers](https://uxplanet.org/claude-skills-2-0-for-product-designers-a86f4518b3ba?source=post_page-----57fbc3d5d09e---------------------------------------)

### Anthropic has recently improved the process of creating new Claude Skills, and this improvement is so significant that…

uxplanet.org

### 7\. Use AI agents to automate activities

Skills are a very powerful mechanism, but Claude Code offers even more advanced tools that can streamline your design process: *AI agents*.

Think of an AI agent as a program you run when you need to solve a particular problem in design. For example, you can create an AI agent that helps you with usability testing, code review, UI/UX audit, etc.

In comparison to Skills, an agent can be fully autonomous. For example, the design system auditor agent can be triggered automatically under a particular condition (i.e., design system change), will validate the change, and share the report with you.

## [Agentic Product Design](https://uxplanet.org/agentic-product-design-2a8e885be535?source=post_page-----57fbc3d5d09e---------------------------------------)

### 5 design tasks you can automate with AI today

uxplanet.org

### Bonus tip: Review everything (seriously!)

Claude works fast but not always correctly. It easy to fall into a trap of “trust AI with everything it does” and face a serious problem like wiping production data.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/0*ktEiLtLuJEJkD_9s)

> Claude = generator and You = validator

You cannot completely eliminate the risk of AI doing the wrong thing, but you can minimize this risk by:

- Planning logic prior to implementation
- Asking for error handling and edge cases
- Running the code audit on a regular basis

## Want to master Claude Code?

Check out my complete guide to Claude Code, packed with highly practical insights on how you can integrate it into your design process. This guide is updated on a weekly basis, so you’ll always get the latest information about Claude Code.

## [Claude Code: Practical Guide for Product Designers](https://babich.gumroad.com/l/claude?source=post_page-----57fbc3d5d09e---------------------------------------)

### Practical guide for product designers who want to master Claude CodeIt covers the following topics: Claude Code Best…

babich.gumroad.com