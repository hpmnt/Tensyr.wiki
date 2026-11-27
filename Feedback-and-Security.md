# Feedback and Security

Your reports make Tensyr better. Please send anything that goes wrong, feels confusing or could be better. Small things too.

## Reporting a bug

Bugs are reported on the **[issue tracker](https://github.com/hpmnt/Tensyr/issues)** — in Tensyr, **Settings › About & updates › Report a problem** opens it for you.

1. Search the existing issues first. If your bug is already there, add a 👍 or a comment.
2. Otherwise click **New issue › Bug report** and fill in the form: your Tensyr version (bottom left of the window), the model server involved, what happened, the steps to make it happen, and how often.

You need a free GitHub account to post. Issues are **public** — don't post API keys, passwords, or host names and IP addresses you'd rather keep private (write `gpu-server-01` instead).

## Asking for a server or metric

Use **New issue › Support for a server or metric**. A few lines of the server's metrics page help a lot (remove host names first).

## Suggesting an idea

Use **New issue › Idea or feature request** and describe what you'd like to see or do — the problem you're solving, not only the solution.

## How Tensyr protects itself

- It runs on a current, supported version of **Electron** (45 from Tensyr 0.9.0), so it gets Chromium and Node.js security fixes.
- The dashboard runs in **Chromium's sandbox** with no access to Node.js, from a private `app://` address with a strict content security policy. It only talks to the rest of Tensyr through a small, checked set of messages.
- Links only open Tensyr's own help pages and issue tracker; the window can't be sent to another site; camera, microphone, location and download requests are refused.
- The app can't be started as a plain Node.js program or debugged from the command line, and checks its own files on every start.
- API keys, passwords and passphrases are stored encrypted with Windows DPAPI. Redfish certificates and SSH host keys are trusted the first time and checked every time after. The file browser is read only.
- Every release is built with a dependency audit that reports no known vulnerabilities.

## Reporting a security vulnerability

**Please don't report security problems in a public issue.** Report them privately instead: the **Security** tab of [hpmnt/Tensyr](https://github.com/hpmnt/Tensyr/security) → **Report a vulnerability**.

The [Security Policy](https://github.com/hpmnt/Tensyr/security/policy) explains what to include, what happens next and what is in scope.
