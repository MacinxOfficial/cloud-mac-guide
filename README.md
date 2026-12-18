# Macinx: cloud Mac rental guide

**[Macinx](https://macinx.com) is a cloud Mac rental service. It rents dedicated Apple silicon Macs, Mac mini and Mac Studio, that you use remotely for Xcode and iOS builds, CI/CD runners, testing and AI coding agents.**

Each rental is one whole physical Mac, never shared and never a virtual machine. Rentals run for 1, 6 or 12 months, are paid upfront with cryptocurrency, and never renew automatically.

🌐 Website: **[macinx.com](https://macinx.com)** · 💲 [Macs & pricing](https://macinx.com/pricing/) · ℹ️ [About Macinx](https://macinx.com/about-us/) · ✉️ [Contact](https://macinx.com/contact/)

---

## Contents

- [Who this is for](#who-this-is-for)
- [Macs and prices](#macs-and-prices)
- [How renting works](#how-renting-works)
- [Connecting to your Mac](#connecting-to-your-mac)
- [Guide: a self-hosted GitHub Actions runner on your Mac](#guide-a-self-hosted-github-actions-runner-on-your-mac)
- [Guide: running AI coding agents on a Mac that stays on](#guide-running-ai-coding-agents-on-a-mac-that-stays-on)
- [FAQ](#faq)
- [Links](#links)

---

## Who this is for

| You are… | What a dedicated cloud Mac gives you |
|---|---|
| **An iOS or macOS developer on Windows or Linux** | Xcode, the iOS Simulator and Apple's signing tools, so you can build and ship to TestFlight and the App Store |
| **A team paying per minute for hosted macOS CI** | A self-hosted runner for GitHub Actions, GitLab CI or Jenkins at a flat monthly price, with caches that stay warm between builds |
| **Someone running AI coding agents** | A Mac that keeps working when your laptop is closed, for agents such as Claude Code or Codex (with your own AI accounts) |
| **A QA or automation engineer** | Safari and macOS testing, Fastlane lanes, archiving and notarisation, `launchd` jobs and Mac-only scripts |

## Macs and prices

Starting prices on a 12-month term. Shorter terms (1 or 6 months) cost more per month. Every term is paid in full at checkout, in US dollars.

| Mac | Chip | Memory / storage | From (per month) |
|---|---|---|---|
| Mac mini | M4 | 16 GB / 256 GB | USD 119 |
| Mac mini | M6 | 16 GB / 256 GB | USD 129 |
| Mac mini | M5 Pro | 24 GB / 512 GB | USD 399 |
| Mac Studio | M5 Max | 36 GB / 512 GB | USD 599 |
| Mac Studio | M5 Ultra | 96 GB / 1 TB | USD 1,299 |

👉 Current prices and live availability: **[macinx.com/pricing](https://macinx.com/pricing/)**

Need several Macs, a longer term or a special setup? **[Request a quote](https://macinx.com/quote/)**. Nothing is charged until you confirm it.

## How renting works

1. **Choose a Mac and a rental length** on the [pricing page](https://macinx.com/pricing/), then check out.
2. **Pay the full term upfront with cryptocurrency** (USDT, BTC, ETH and more) through NOWPayments. Card payments are not offered.
3. **Get your access details** in the Macinx Customer Portal.
4. **Connect** from Windows, Linux, another Mac or a tablet.

The rental ends at the end of the term. Nothing renews or is charged automatically.

## Connecting to your Mac

Your host name, user name and connection method are shown in the Customer Portal. Typical ways in:

**Terminal (SSH)**: from macOS, Linux or Windows (PowerShell, Windows Terminal):

```bash
ssh your-user@your-mac-host
```

**Full macOS desktop**:
- From a Mac: open Finder → Go → Connect to Server, and enter `vnc://your-mac-host`.
- From Windows or Linux: use any VNC client with the details from the portal.

**Tip:** add your SSH key once and you won't need to type a password again:

```bash
ssh-copy-id your-user@your-mac-host
```

## Guide: a self-hosted GitHub Actions runner on your Mac

A dedicated Mac makes a good macOS runner: the same machine every time, warm caches, and a flat price instead of per-minute billing.

**1. Create the runner in GitHub.** In your repository (or organisation): **Settings → Actions → Runners → New self-hosted runner**, choose **macOS** and **ARM64**. GitHub shows download and config commands with a one-time token.

**2. Run those commands on your Mac** (over SSH). They look like this:

```bash
mkdir actions-runner && cd actions-runner
# download and unpack the runner package (copy the exact lines GitHub shows you)
./config.sh --url https://github.com/YOUR-ORG/YOUR-REPO --token YOUR-TOKEN
```

**3. Install it as a service** so it starts again after a reboot:

```bash
./svc.sh install
./svc.sh start
```

**4. Use it in a workflow:**

```yaml
jobs:
  build:
    runs-on: [self-hosted, macOS, ARM64]
    steps:
      - uses: actions/checkout@v4
      - name: Build
        run: xcodebuild -scheme YourApp -destination 'generic/platform=iOS' build
```

The full step-by-step article: **[How to set up your own macOS runner for GitHub Actions](https://dev.to/macinx/how-to-set-up-your-own-macos-runner-for-github-actions-step-by-step-3bnn)**

📊 Compare the cost with hosted macOS minutes: **[macOS CI cost calculator](https://macinx.com/tools/macos-ci-cost/)**

## Guide: running AI coding agents on a Mac that stays on

Long agent sessions stop when a laptop sleeps. On a rented Mac they keep going.

1. Connect over SSH.
2. Start a `tmux` session so the agent keeps running after you disconnect:
   ```bash
   brew install tmux
   tmux new -s agent
   ```
3. Start your agent inside it (with your own AI account), then detach with `Ctrl-b` then `d`.
4. Come back any time:
   ```bash
   tmux attach -t agent
   ```

   ## Use your own Mac first, GitHub-hosted as a fallback

GitHub-hosted macOS runners have been short of capacity since November 2026, and jobs are often cancelled after 15 minutes in the queue. The example in [`examples/self-hosted-mac-with-hosted-fallback.yml`](examples/self-hosted-mac-with-hosted-fallback.yml) checks whether one of your own self-hosted Macs is online and idle. If it is, the build runs there; if not, it falls back to `macos-15` on GitHub.

Setup:

1. Register your Mac as a self-hosted runner (Settings → Actions → Runners → New self-hosted runner). It gets the labels `self-hosted`, `macOS` and `ARM64`.
2. Create a fine-grained token with "Administration: read" on the repository and save it as the secret `RUNNER_STATUS_TOKEN`.
3. Copy the workflow into `.github/workflows/`.

Safety: don't run pull requests from forks on a persistent self-hosted Mac. Fork PRs can't read secrets, so with this workflow they fall back to the hosted runner automatically.
## FAQ

**Is it a real Mac or a virtual machine?**
A real one. Each customer gets their own physical Mac mini or Mac Studio, never shared.

**Can I use it from Windows or Linux?**
Yes. Connect with DeskIn remote desktop, by SSH, or with Apple Screen Sharing / a VNC client for the full macOS desktop.

**How do I pay?**
With cryptocurrency (USDT, BTC, ETH and more) through NOWPayments. The full term is paid upfront.

**Does it renew automatically?**
No. Your rental ends at the end of the term unless you renew it yourself.

**Can my team rent several Macs?**
Yes. Order online, or [request a quote](https://macinx.com/quote/) for a larger setup.

**Is Macinx part of Apple?**
No. Macinx is an independent service and is not affiliated with Apple Inc.

## Links

- 🌐 Website: [macinx.com](https://macinx.com)
- ℹ️ About: [macinx.com/about-us](https://macinx.com/about-us/)
- 💲 Pricing: [macinx.com/pricing](https://macinx.com/pricing/)
- 🧭 How it works: [macinx.com/how-it-works](https://macinx.com/how-it-works/)
- 📝 Blog: [macinx.com/blog](https://macinx.com/blog/)
- ✍️ DEV: [dev.to/macinx](https://dev.to/macinx)
- 🐘 Mastodon: [@macinx@mastodon.social](https://mastodon.social/@macinx)
- ✉️ Contact: [macinx.com/contact](https://macinx.com/contact/)

---

<sub>Mac, Mac mini, Mac Studio, macOS and Xcode are trademarks of Apple Inc. Macinx is an independent service and is not affiliated with or endorsed by Apple Inc. Prices in this README are starting prices as of December 2026; the [pricing page](https://macinx.com/pricing/) always shows the current ones.</sub>
