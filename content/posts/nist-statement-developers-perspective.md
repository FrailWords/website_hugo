---
title: "The NIST Statement on Cryptography - A Developer's Perspective"
date: 2026-12-31
draft: false
image: "/images/nist-statement-og.png"
description: "I read the NIST statement on moving away from some of the cryptography we all use, checked my own SSH key and replaced it."
tags: ["software-engineering", "security", "cryptography", "ssh"]
---

I recently read a <a href="https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography" target="_blank" rel="noopener noreferrer">statement</a> from NIST, the US agency that sets cryptography standards. It asks people to move away from some of the cryptography we all use, and it's a lot to take in if you don't follow the subject.

One of the things on the list is *Ed25519*, the type of SSH key I was using to push code to GitHub.

Whenever I need an SSH key, I just follow the steps on GitHub's help page and get back to work. No one can break these keys anyway, so does it really matter?

So I wanted to find out:

- what my laptop was using
- what NIST wants replaced, and by when
- whether login tokens and API keys have the same problem
- what to change

## What Happened in December

{{< figure size="narrow" src="/images/my-ssh-key/december.svg" alt="Timeline of December 2026. 2 December, US government: AI labs found problems in some cryptography. 5 December, Anthropic and OpenAI: the weaknesses are in the maths, with no details. 9 December, GitHub stops recommending Ed25519 for new keys. 11 December, cryptographers ask the labs for access, and over 350 have signed. 30 December, NIST: replace Ed25519 and P-256 quickly" >}}

The other statements are from the <a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/" target="_blank" rel="noopener noreferrer">US government</a>, the <a href="https://www.anthropic.com/news/joint-statement-cryptography" target="_blank" rel="noopener noreferrer">AI labs</a> and the <a href="https://cryptography-letter.ai" target="_blank" rel="noopener noreferrer">cryptographers</a>.

## In Short

- Nothing is publicly known to be broken today. The labs say the findings "aren't an immediate threat to the public".
- Existing Ed25519 keys still work on GitHub.
- GitHub now recommends a different type for new keys, so I changed mine.
- If you use GitHub over HTTPS, there's no SSH key to replace.

## What My Laptop Was Using

This command shows what my laptop and GitHub agree on. I ran it before changing my key:

```text
$ ssh -v -T git@github.com 2>&1 | grep -E 'kex: (algorithm|host key)|Server accepts'
debug1: kex: algorithm: mlkem768x25519-sha256
debug1: kex: host key algorithm: ssh-ed25519
debug1: Server accepts key: ssh_key_personal ED25519 SHA256:LS2BVS9J... agent
```

{{< figure size="narrow" src="/images/my-ssh-key/two_jobs.svg" alt="Between my laptop and GitHub, encrypting the connection already uses a post-quantum algorithm, and proving who we are still uses Ed25519" >}}

The first line is about encrypting the connection. The `mlkem768` in it is a *post-quantum* algorithm, which is the kind NIST wants everyone to use. It came with OpenSSH, so I didn't have to do anything.

The other two lines are about identity, first GitHub's and then mine. Both still use Ed25519, and mine is the one I can change.

## What NIST Wants Replaced

I had been seeing most of these names for years, in file names like `id_rsa` and `id_ed25519` and in token settings like `ES256`.

{{< figure size="narrow" src="/images/my-ssh-key/nist_dates.svg" alt="Where I had seen each type and how long NIST accepts it. Ed25519, my old SSH key, and P-256, in ES256 login tokens: deprecated in 2027 and not allowed from 2028. RSA, in id_rsa key files, and P-384, on GitHub's help page: accepted through 2028, deprecated from 2029, not allowed from 2033. ML-KEM, in my SSH connection, and ML-DSA, which GitHub doesn't take yet: accepted throughout" >}}

So if your key is Ed25519 or P-256, <a href="https://csrc.nist.gov/projects/crypto-transitions" target="_blank" rel="noopener noreferrer">NIST</a> wants it replaced by the end of 2027. RSA and P-384 have a few more years.

2033 is when NIST plans to retire all the older types, leaving only the last two rows, which are the post-quantum ones.

NIST is acting on the AI labs' findings, which it says "pose a risk to some traditional public key cryptography". The labs say the post-quantum types aren't affected.

### Is Ed25519 Broken?

{{< figure size="narrow" src="/images/my-ssh-key/unanswered.svg" alt="I sit at my laptop asking if my key is broken. NIST says to replace the key, and the findings are in a locked folder" >}}

From what I could find, NIST doesn't say it's broken. The labs haven't said which algorithms are affected, or how an attack works.

### Who Can Check

I'm not a cryptography person. I rely on researchers who know better, and they normally check each other's published work.

This time most of them can't check either. More than 350 have signed <a href="https://cryptography-letter.ai" target="_blank" rel="noopener noreferrer">a letter</a> asking the labs for access to the AI models.

I find the new algorithms easier to trust, because NIST picked them through an open contest that ran for years.

## Login Tokens and API Keys

From what I could find, login tokens (JWTs) can have the same problem. It depends on the `alg` field in the token:

- `ES256` uses P-256, and `EdDSA` usually uses Ed25519. NIST wants both replaced.
- `RS256` and `ES384` use RSA and P-384, which NIST accepts for longer.

So `RS256` or `ES384` would be the temporary choices here. If you use a login provider, the key is theirs to change.

A key that signs tokens for every user seems more important to me than my SSH key.

API keys don't have this problem, because they're just shared secrets.

## What I Changed on My Laptop

### Finding the Type

I listed the keys SSH can use, and the public keys saved as files:

```bash
ssh-add -l
find ~/.ssh -name '*.pub' -exec ssh-keygen -l -f {} \;
```

The type is at the end of each line:

```text
256 SHA256:LS2BVS9J... ssh_key_personal (ED25519)
```

The ones on NIST's list are `ED25519`, and `ECDSA` with 256 at the start, which is P-256.

### Picking the New Type

I wanted a post-quantum key. OpenSSH can make one, but GitHub <a href="https://thelazybyte.com/blog/github-ssh-mldsa44-ed25519-key/" target="_blank" rel="noopener noreferrer">doesn't accept that type yet</a>. That left two older types:

- **P-384**, which GitHub now <a href="https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent" target="_blank" rel="noopener noreferrer">recommends</a>. AWS EC2 key pairs don't take it though, <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/create-key-pairs.html" target="_blank" rel="noopener noreferrer">only RSA and Ed25519</a>.
- **RSA with 4096 bits**, which NIST accepts through 2028. I picked this one, because I keep my keys in 1Password and it only <a href="https://www.1password.dev/ssh/agent" target="_blank" rel="noopener noreferrer">supports Ed25519 and RSA</a>.

I made mine in 1Password. For a key saved as a file, GitHub's commands for the two are:

```bash
# P-384 (ssh-keygen calls it ecdsa)
ssh-keygen -t ecdsa -b 384

# RSA with 4096 bits
ssh-keygen -t rsa -b 4096
```

Either one is a temporary choice, until GitHub supports the post-quantum type.

### Switching to the New Key

I kept the old key until the new one worked.

The steps use `new_key.pub`, because 1Password holds the private half and SSH only needs the public file to find it. For a private key saved as a file, steps 2 and 3 use `new_key` instead.

1. I added the new public key to GitHub twice, as an authentication key and as a signing key.
2. I tested the new key on its own:

   ```bash
   ssh -o IdentitiesOnly=yes -o IdentityFile=~/.ssh/new_key.pub -T git@github.com
   ```

3. I set the new key for GitHub in `~/.ssh/config`:

   ```text
   Host github.com
     IdentityFile ~/.ssh/new_key.pub
     IdentitiesOnly yes
   ```

4. I set the new key for signing commits:

   ```bash
   git config --global gpg.format ssh
   git config --global user.signingkey ~/.ssh/new_key.pub
   git config --global commit.gpgsign true
   ```

5. I removed the old key from GitHub and from my laptop.

Commits that GitHub has already verified <a href="https://github.blog/changelog/2024-12-10-persistent-commit-signature-verification-is-generally-available/" target="_blank" rel="noopener noreferrer">stay verified</a>, even without the old key.

Deploy keys, CI jobs and servers can have keys of their own. I only changed the key on my laptop.

### Separate Keys for Work

I use a different email and key for work. All my work repos are inside one folder, which I'll call `~/work` here. These commands tell Git to use my work email and key for every repo in that folder:

```bash
git config --global 'includeIf.gitdir:~/work/.path' '~/.gitconfig-work'
git config --file ~/.gitconfig-work user.email "me@work.example"
git config --file ~/.gitconfig-work user.signingkey ~/.ssh/work_key.pub
```

## Does It Really Matter?

I think it does. I don't need to know the maths, but I should know which keys I'm using and when to change them.

---

*Written with help from Claude, which is made by Anthropic.*

---

**References**

1. <a href="https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent" target="_blank" rel="noopener noreferrer">GitHub: generating a new SSH key</a>
2. <a href="https://csrc.nist.gov/projects/crypto-transitions" target="_blank" rel="noopener noreferrer">NIST: cryptographic algorithm transitions</a>
3. <a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/" target="_blank" rel="noopener noreferrer">Joint statement from ONCD, NSA and CISA, 2 December 2026</a>
4. <a href="https://www.anthropic.com/news/joint-statement-cryptography" target="_blank" rel="noopener noreferrer">Joint statement from Anthropic and OpenAI, 5 December 2026</a>
5. <a href="https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography" target="_blank" rel="noopener noreferrer">NIST: follow-up to the joint statement, 30 December 2026</a>
6. <a href="https://cryptography-letter.ai" target="_blank" rel="noopener noreferrer">A Statement from Cryptography Researchers, 11 December 2026</a>
7. <a href="https://thelazybyte.com/blog/github-ssh-mldsa44-ed25519-key/" target="_blank" rel="noopener noreferrer">GitHub doesn't accept ssh-mldsa44-ed25519 keys yet</a>
8. <a href="https://www.1password.dev/ssh/agent" target="_blank" rel="noopener noreferrer">1Password: SSH agent and supported key types</a>
9. <a href="https://github.blog/changelog/2024-12-10-persistent-commit-signature-verification-is-generally-available/" target="_blank" rel="noopener noreferrer">GitHub: commit signatures stay verified</a>
10. <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/create-key-pairs.html" target="_blank" rel="noopener noreferrer">AWS: key pairs for EC2 instances</a>
