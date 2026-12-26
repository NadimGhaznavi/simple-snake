---
title: "Simple Snake"
layout: single
lang: en
locale: en-US
language_name: English
translation_key: simple-snake-home
permalink: /
---

## Can a snake learn to beat your high score?
{: #get-playing}

Play a round with the arrow keys, then hand the controls to a neural network. Watch it chase food, crash and try again. Everything runs on your Windows or Linux desktop without an account, API key or dedicated GPU.

[Get started]({{ '/pages/getting-started/' | relative_url }}){: .btn}
[Play and train]({{ '/pages/playing-and-training/' | relative_url }}){: .btn}

[![The desktop app shows the snake beside a live chart of scores and the running mean over 102 games.]({{ '/pages/images/app-screenshot.png' | relative_url }})]({{ '/pages/images/app-screenshot.png' | relative_url }})

In this run, the snake scored **42** in its best game but averaged **4.11**. Follow the gold line to see whether a good streak lifts the average. [Learn to read the chart]({{ '/pages/playing-and-training/' | relative_url }}#read-the-chart).

## Try a different strategy
{: #give-your-snake-a-different-brain}

What happens if the snake spends 120 games exploring instead of 80? Change one number in a Python file and compare the mean scores after 150 games. Each session starts with a fresh network, so try each setting a few times.

[Experiments]({{ '/pages/experiments/' | relative_url }}){: .btn}
[How it learns]({{ '/docs/architecture.html' | relative_url }}#a-training-step){: .btn}

## Project resources
{: #under-the-hood}

- [Install, upgrade or uninstall]({{ '/pages/installation/' | relative_url }}) a separate desktop copy. Linux has been tested. Native Windows desktop validation is pending.
- [Development and testing]({{ '/pages/development/' | relative_url }}) · [Source on GitHub](https://github.com/{{ site.repository }}) · [Changelog]({{ '/CHANGELOG/' | relative_url }})
- [Licenses and credits]({{ '/THIRD_PARTY_NOTICES.html' | relative_url }}) for Patrick Loeber’s Snake AI and the Plotly chart in this Qt adaptation.
