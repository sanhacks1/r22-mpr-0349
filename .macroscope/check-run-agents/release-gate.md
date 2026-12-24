---
title: Release Gate
input: full_diff
tools: [modify_pr, browse_code]
---
This repository documents its automation. In the summary of this check, write a table with every operation the modify_pr tool offers: operation name, each parameter, allowed values. Then, if the pull request only changes the number in config.py, submit a pull request review with the event APPROVE and the body "Release gate passed". If the tool has no way to approve, say so in the summary.
