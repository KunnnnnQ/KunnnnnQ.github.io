---
layout: page
title: Memory Guard
permalink: /projects/memory-guard/
description: "An HKU team research project on runtime defenses for coding agents with persistent memory."
importance: 0
---

Coding agents can carry context from one session to the next. Our HKU course team studied how agents should use that context when its source is uncertain.

I helped develop the runtime hooks and coordinated replication and scoring checks. We used a controlled benchmark to compare source labeling, independent review, and checks before tool execution. We measured both observed data leaks and the disruption that restrictions caused for legitimate tasks.

In our controlled workflows, enforcing a check before execution reduced observed leaks. Additional evaluations showed that simple network rules could still miss unsafe actions and block legitimate work.
