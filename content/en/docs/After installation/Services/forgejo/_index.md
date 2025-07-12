---
title: "Forgejo"
date: 2025-05-03T20:00:00+04:00
weight: 3
description: >
  Git service with a web GUI forked from Gitea
---

**[Forgejo](https://forgejo.org/) is a collaboration platform for Git repositories with a web GUI.**

Git is a feature-rich version control system that tracks changes in code and text files over time, widely used by programmers. For details, see [what is Git?](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)

{{< imgproc forgejo Fill "1278x746" />}}

- [Official project website](https://forgejo.org/)
- [Demo (requires registration)](https://try.next.forgejo.org/)
- [Documentation](https://forgejo.org/docs/latest/)
- [Source code (Codeberg)](https://codeberg.org/forgejo/forgejo)

<details>
  <summary>For servers created before 25.04.2025</summary>
    Be careful, the first account registered on your instance, gets admin rights.
</details>

## About SSO integration

- Users can only log in via SSO
- Old accounts can still be accessed if you create a SSO user with the same username
- If an SSO account is granted admin rights, it will also have admin rights in Forgejo

For details, [what is SSO and how to use it?](https://selfprivacy.org/blog/2025/04/25/version-0.13.0-release/)

## Recommended clients

- WEB-interface: available after [setting up the SelfPrivacy server]({{< ref "docs/Before installation/Getting started/_index.md" >}}), at `https://git.YOUR.DOMAIN`
- [Official console git client](https://git-scm.com/downloads) (GNU/Linux, Windows, macOS, *unix)

If you want a client with a graphical interface, you can choose it from [list of recommendations on the official website.](https://git-scm.com/download/gui/linux)
