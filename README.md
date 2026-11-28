# Ribose CLA signatures

A public signature venue for the [Ribose CLA](https://github.com/riboseinc/cla):
for contributors who prefer not to authorize the Ribose CLA GitHub App,
a pull request to this repository — together with the `@ribose-cla agree`
command — is enough to sign.

## How to sign from here

**Comment `@ribose-cla agree` on the pinned sign-here issue.** That
comment IS the signature: the App records it — bound to your GitHub
login, the agreement edition with its sha256, and this thread — and its
reply names the exact ICLA version you signed (currently **Individual
CLA v1.1**) with a link to the full text. No fork, no file, no pull
request.

Prefer a pull request? Add `signatures/<your-login>.md` (a single line
with your login) and comment the same command on it — the merged PR is
the public audit trail. Any pull request you author in any Ribose
repository works the same way.

`@ribose-cla help` lists every command; `@ribose-cla status` shows your
coverage at any time.

## The authoritative record

The pull request is the public evidence. The authoritative legal record
is the append-only signature data of the Ribose CLA system — view your
own record, with the exact edition text and its hash, at
<https://cla.ribose.com/agreements>.

## Why this works

GitHub's webhook signatures authenticate that the `@ribose-cla agree`
comment came from your account: no OAuth authorization, no app install,
no portal visit. One signature covers your contributions to every Ribose
organization.

## For security-advisory reporters

GitHub does not let any integration — including the CLA App — see
[security advisories or their temporary private
forks](https://docs.github.com/en/code-security/security-advisories/collaborating-in-a-temporary-private-fork-to-resolve-a-security-vulnerability),
so `@ribose-cla` cannot answer on an advisory page or in an advisory
fork. You are welcome to sign here, at
<https://cla.ribose.com/icla>, or by any pull request in a Ribose
repository you contribute to. Just never open a public pull request
carrying details of an unpublished vulnerability.
suite creation probe 2026-11-28T06:42:48Z
