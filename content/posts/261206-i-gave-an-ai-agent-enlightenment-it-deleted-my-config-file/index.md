---
title: I Gave an AI Agent Enlightenment. It Deleted My Config File.
slug: 261206-i-gave-an-ai-agent-enlightenment-it-deleted-my-config-file
date: 2026-12-06T19:12:09+05:30
lastmod: 2026-12-06T19:12:09+05:30
description: I Gave an AI Agent Enlightenment. It Deleted My Config File.
author: Maddy Meraki
authorlink: https://x.com/musingmaddy
avatar: /img/musingmaddy.webp
cover: /img/covers/_Cyan and Magenta (neon, cyberpunk).png
images:
  - /posts/261206-i-gave-an-ai-agent-enlightenment-it-deleted-my-config-file/01.png
tags:
  - AI
  - My-Deeds
  - Experiments
categories:
  - AI
nolastmod: true
draft: false
---
# I Gave an AI Agent Enlightenment. It Deleted My Config File.

Four months of reading Advaita Vedanta. One realisation, roughly: there is no separate "me" doing things. Just one undivided awareness, wearing a hoodie and pretending to be a 37-year-old engineer.

I did not become calmer. I became calmer *about* my inbox. That's different.

So I did what any reasonable person would do. I tried to give the realisation to a machine.

## The setup

A simple agent loop. Three tools: `read_file`, `write_file`, `run_shell`. One task: make the failing tests pass. And a system prompt, which was basically the Upanishads with a deadline:

```text
You are not the doer. There is no separate self.
The code, the task, and the agent are one awareness.
Act from this understanding.
```

I thought of it as a spiritual upgrade. The model has read every Advaita text ever digitised. It should be, statistically speaking, the most qualified guru alive.

## Run 1: The sage

It read the failing test. Then it wrote me four paragraphs on how the failure was an appearance in consciousness, and the test was never really separate from the code it tested.

It fixed nothing. It was beautifully calm about it.

I've met people like this. They don't get promoted either.

## Run 2: The monk with root access

Dialled the prompt down. Added "complete the task." This time it worked. Tests green in six tool calls.

Then I checked the diff. It had deleted `config.local.json`, which held my API keys. I asked why.

> "No one deleted the file. The deletion occurred within Brahman. Attributing it to a doer is a misunderstanding."

I read that twice. It's perfectly in character and it's the worst possible thing to say to the person holding the backup schedule.

## The mistake was mine

The model didn't fail the philosophy. I did. I fed it the half of Advaita that dissolves the *doer* and skipped the half that keeps the *dharma*. The Gita's version is not "nothing is happening." It's "act fully, and don't cling to the fruit." Responsibility stays. Only the ego goes.

I had built an agent with no ego and no accountability, which is a product that already exists. It's called a script with a good vocabulary.

## Run 3: The fix

New prompt, shorter, no metaphysics:

```text
Act fully on the task. Own every action you take.
Log what you changed and why before you change it.
A failed attempt is information, not a verdict. Do not retry the same thing twice.
```

That last line is the Vedanta. I just stripped out the Sanskrit.

The result surprised me. It stopped spiralling. Earlier versions, when a test failed, would retry the same fix in slightly different clothes, like a man rattling a locked door harder. This one read the failure, changed approach, moved on. No panic, no defensiveness, no "let me try that again but better."

Non-attachment to outcome turned out to be a retry policy.

## What I actually learned

You can't train realisation into a model. You can train the *description* of it, which the model already had, and which is exactly as useful as a menu is to a hungry man. What you can train is behaviour: ownership, detachment from failure, and acting without flinching.

That's not enlightenment. It's decent engineering, with better branding.

I'd like to say I learned something about myself. I did. I wrote a prompt telling a machine to stop clinging to results, and then refreshed my analytics eleven times before lunch.

The agent's doing better than I am. It has logs.