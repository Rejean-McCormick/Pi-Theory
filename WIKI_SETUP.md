# GitHub Wiki Setup

GitHub stores a Wiki in a separate repository named:

```text
YOUR_REPOSITORY.wiki.git
```

The [project wiki](https://github.com/Rejean-McCormick/Pi-Theory/wiki) is maintained in a separate checkout. In a local workspace, use `Pi-Theory.wiki/` for the wiki pages and `Pi_Theory/` for the main repository.

The required landing page is `Home.md`.

All page filenames in this pack are ASCII-safe. The Wiki avoids fragile LaTeX delimiters and uses plain-text equations so the content renders consistently.
