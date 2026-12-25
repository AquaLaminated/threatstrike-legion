# ThreatStrike Legion - End User License Agreement

> This is a copy of the agreement published at
> <https://threatstrike.ai/eula.html>.

Effective May 26, 2026 · Last updated December 24, 2026

This Agreement governs your use of ThreatStrike Legion, a desktop pentest
workstation for macOS and Linux (the "Software"). It also covers the
ThreatStrike Shield browser extension, including its free tier and the paid
Shield Pro upgrade, on the terms set out in Section 15. Please read it carefully
before installing or using either product.

PLEASE READ THIS AGREEMENT CAREFULLY. BY DOWNLOADING, INSTALLING, OR USING THE
SOFTWARE YOU AGREE TO BE BOUND BY THIS AGREEMENT. IF YOU DO NOT AGREE, DO NOT
INSTALL OR USE THE SOFTWARE.

## 1. Grant of License

The Software is licensed, not sold, and is made available under one of four
license types that you activate inside the Software. Subject to your compliance
with this Agreement, Licensor (ThreatStrike LLC) grants you a limited,
non-exclusive, non-transferable, non-sublicensable, revocable license to install
and use the Software solely for your own internal use on devices you personally
own and control (or, for a Team license, devices within your organization), as
follows:

- **Free Trial.** When you activate a trial, Licensor grants you the license
  described above to use the full Software for an evaluation period of three (3)
  days from activation. Reports generated during a trial carry a ThreatStrike
  watermark. One trial is available per device, and no payment information is
  required to begin. When the trial period ends, the Software stops functioning
  until you purchase and activate a paid license.

- **Personal License ($99.99/year).** An annual license for non-commercial use
  only. Permitted uses include personal labs, Capture-the-Flag competitions,
  self-directed learning, and personal security research. A Personal license key
  may be active on up to three (3) devices you personally own and control. Each
  license term is one (1) year; see *Renewal and cancellation* below.
  **Non-commercial restriction:** a Personal license may not be used for paid
  client engagements, consulting or contract security work, bug bounty programs
  where compensation is received, Managed Security Service Provider (MSSP/MSP)
  services, internal corporate assessments conducted on behalf of an employer or
  client, or the generation of client-deliverable reports for compensation. Any
  of those uses requires a Consultant or Team license.

- **Consultant License ($499.99/year).** An annual license for individual
  commercial practitioners. Permitted uses include all Personal-license uses
  plus paid client engagements, solo consulting and contract security work, bug
  bounty programs, and client-ready reporting. A Consultant license key may be
  active on up to three (3) devices you personally own and control. Each license
  term is one (1) year; see *Renewal and cancellation* below.

- **Team License ($1,999.99/year).** An annual license for teams and
  organizations. Permitted uses include all Consultant-license uses plus
  multi-seat deployment, MSSP/MSP engagements, and internal corporate security
  assessments. A Team license key may be active on up to ten (10) devices within
  your organization. Each license term is one (1) year; see *Renewal and
  cancellation* below.

You may release ("deactivate") a device from within the Software to free that
activation for use on a different device. Licensor may issue updated seat counts
or license terms in future versions; the terms in effect at the time of your
purchase govern your license.

**Renewal and cancellation.** How a paid license renews depends on how you pay:

- **Card and other Stripe payments renew automatically.** A Personal,
  Consultant, or Team license bought through Stripe's checkout is a yearly
  subscription. It renews automatically at the end of each year, and Stripe
  charges your payment method on file the yearly price shown at checkout, until
  you cancel. Each renewal extends the same license key for another year; you do
  not need to enter a new key. If the price changes, you will be told by email
  before the new price applies to a renewal, and you can cancel before then.

- **You can cancel at any time** from the [Stripe billing
  portal](https://billing.stripe.com/p/login/00w7sKdoRaGI33mdFAasg00), signing in
  with the email address you used at checkout. Cancelling stops future renewals.
  Your license keeps working until the end of the year you have already paid
  for, and then stops. If a renewal payment fails and is not completed, the
  license likewise stops at the end of the paid year.

- **Cryptocurrency purchases do not renew.** A license bought with
  cryptocurrency through NOWPayments lasts one (1) year from purchase and is
  never charged again. To keep using the Software after that year, buy a new
  license.

**Refunds.** If you paid by card or another Stripe payment method, you may
request a full refund within thirty (30) days of your first purchase or of any
yearly renewal charge by emailing
[security@threatstrike.ai](mailto:security@threatstrike.ai) with your license
key or the email address you used at checkout. When a payment is refunded in
full, or a chargeback or payment dispute is opened, the license key is revoked
and the Software stops working at its next license check; refunding a renewal
charge ends the license, since that charge paid for the current year. A refund
also cancels the subscription, so you will not be charged again. Cryptocurrency
payments are final and non-refundable, except where a refund is required by
applicable law. Nothing in this Agreement limits any rights you have under
consumer-protection laws that cannot be waived by contract.

**Activation and validation.** The Software requires a valid license key or an
active trial. It contacts Licensor's licensing service when you activate a key
or start a trial, each time it starts, every six (6) hours while it is open, and
when you deactivate a device. For licensing purposes only, it transmits your
license key, a device identifier ("machine ID") that is one-way hashed on your
device, and a random one-time value. When you start a trial it also sends a
one-way hashed device fingerprint, computed on your device from the machine ID,
network hardware (MAC) addresses, host name, operating system, and processor
type, so that only one trial is issued per device; the underlying values are
never sent. The six-hour check, the one-time value, and the device fingerprint
apply to version 0.7 and later of the Software. The licensing service also sees
the IP address each request comes from. The Software does not transmit your
engagement data, credentials, targets, scans, or findings for licensing. If the
Software cannot reach the licensing service, a paid license keeps working for up
to fourteen (14) days after its last successful check (two (2) days for a
trial). The data involved is described in our [Privacy
Policy](https://threatstrike.ai/privacy-policy.html). You will not circumvent,
disable, tamper with, or attempt to defeat the Software's licensing, activation,
device-limit, or validation mechanisms, and you will not use a license key you
are not authorized to use. Licensor may suspend or revoke any license that is
shared beyond its permitted device count, obtained fraudulently, charged back,
or otherwise used in breach of this Agreement.

**Payments.** Paid licenses are sold through Licensor's third-party payment
processors: Stripe, for cards and the other payment methods its checkout offers,
and NOWPayments, for cryptocurrency. Their checkout and billing terms apply to
your purchase in addition to this Agreement. Licensor never receives your full
card number, bank details, or wallet credentials. Your license key is emailed to
the address you give at checkout.

## 2. Restrictions

You will not, and will not permit any third party to:

- copy, distribute, sublicense, sell, rent, lease, or otherwise transfer the
  Software or any access to it;

- modify, translate, adapt, or create derivative works of the Software;

- reverse engineer, decompile, disassemble, or attempt to derive the source code
  of the Software, except (and only to the extent) such restriction is expressly
  prohibited by applicable law;

- remove, obscure, or alter any proprietary or attribution notices in the
  Software;

- use the Software, in whole or in part, to build or improve a competing product
  or service;

- use the Software to perform any activity that violates any applicable law,
  regulation, or third-party right, including without limitation unauthorized
  access to any computer system, network, account, or device.

## 3. Authorized Use; Your Representations

The Software is a dual-use computer security testing tool. You represent and
warrant, on each occasion you use the Software, that:

- you will only use the Software to assess computer systems and networks that
  you own or for which you have obtained explicit prior written authorization to
  test;

- you are solely responsible for ensuring your use complies with all applicable
  laws, including without limitation the U.S. Computer Fraud and Abuse Act (18
  U.S.C. § 1030), the Wiretap Act, the Stored Communications Act, the U.K.
  Computer Misuse Act 1990, the EU NIS2 Directive, and any other laws of any
  jurisdiction in which you or your target operates;

- you are at least 18 years old (or the age of majority where you live) and have
  the legal capacity to enter into this Agreement.

**You assume all risk.** Misuse of the Software may violate computer-fraud,
anti-hacking, wiretap, and export laws and may carry civil and criminal
penalties. Licensor has no ability to verify what you do with the Software and
disclaims all liability for any unauthorized, illegal, or unethical use.

Some categories of tooling bundled with or invoked by the Software carry
additional category-specific legal risk that you acknowledge and accept by using
them:

- Wireless capture tools (for example, aircrack-ng, airodump-ng, hcxdumptool,
  wifite, bettercap, bluetoothctl) can intercept wireless transmissions you are
  not a party to. In many jurisdictions this engages wiretap or interception
  statutes (in the United States, 18 U.S.C. § 2511) regardless of whether the
  captured traffic is encrypted. Use these tools only on networks you own or are
  explicitly authorized to test.

- Digital-forensics tools (for example, volatility3, sleuthkit, plaso, chainsaw,
  hayabusa) may operate on data that, if later introduced in legal proceedings,
  must satisfy chain-of-custody, integrity, and admissibility requirements.
  Licensor makes no representation that the Software's handling of artifacts
  satisfies any such requirements; you are responsible for your forensic process
  and documentation.

- Exploitation frameworks and offensive payloads (for example, metasploit,
  impacket, evil-winrm, sqlmap) may be subject to export controls under U.S. or
  other regulations. See § 11 Export Controls.

## 4. Ownership

**The Software is licensed, not sold.** Licensor and its licensors retain all
right, title, and interest in and to the Software, including all intellectual
property rights. Nothing in this Agreement grants you any ownership rights in
the Software.

## 5. Third-Party Components

The Software may include or depend on third-party open-source software
("Third-Party Components"), and may invoke third-party command-line tools that
you install separately, including but not limited to:

- network scanners (for example nmap, masscan, rustscan);

- web reconnaissance and fuzzers (for example ffuf, gobuster, nuclei, wpscan,
  sqlmap);

- authentication and password tools (for example hydra, hashcat, john,
  crackmapexec, evil-winrm, impacket, smbmap, smbclient);

- wireless capture tools (for example aircrack-ng, airodump-ng, hcxdumptool,
  wifite, bettercap, bluetoothctl);

- digital-forensics and incident-response tools (for example volatility3,
  sleuthkit, plaso, chainsaw, hayabusa);

- network defense and analysis tools (for example suricata, zeek, tshark);

- malware-analysis tools (for example clamscan, yara, capa, floss, ssdeep,
  exiftool);

- and many others installed at your direction.

Use of Third-Party Components is governed by the terms of their respective
licenses, which are available with each tool or upon request. You are solely
responsible for installing, configuring, and using each tool in compliance with
its license and with all applicable laws. Licensor is not responsible for the
operation, output, or terms of any third-party tool invoked by the Software,
including any tool installed via the Software's in-app installer.

## 6. AI Services and Data Egress

The Software supports six AI engine modes, selected by you in Settings. The
choice you make determines what data leaves your device:

- Claude CLI (via the Claude Code CLI, signed in to your own Claude plan) and
  Claude API (via an Anthropic API key), governed by Anthropic's [Usage
  Policy](https://www.anthropic.com/legal/aup) and
  [Consumer](https://www.anthropic.com/legal/consumer-terms) /
  [Commercial](https://www.anthropic.com/legal/commercial-terms) Terms.

- OpenAI / ChatGPT (via an OpenAI API key), governed by OpenAI's [Terms of
  Use](https://openai.com/policies/terms-of-use/) and [Usage
  Policies](https://openai.com/policies/usage-policies/).

- Google Gemini (via a Google AI Studio API key, using Google's
  OpenAI-compatible endpoint), governed by Google's [Generative AI
  Terms](https://policies.google.com/terms/generative-ai) and the [Gemini API
  Additional Terms](https://ai.google.dev/gemini-api/terms).

- Local LLM (via an OpenAI-compatible server running on the same computer, such
  as Ollama, LM Studio, vLLM, or llama.cpp), governed by the terms of whichever
  software and model you have installed locally (for example, [Ollama
  Terms](https://ollama.com/terms)). The Software only accepts a local
  (loopback) address for this engine. Chat, output explanations, and report
  drafting that use this engine send no data off your device. This engine does
  not run the AI operator; see "AI operator engine" below.

- opencode (via the opencode command-line tool, which you install and configure
  yourself). Your engagement context goes to whichever model provider you have
  configured in opencode, under that provider's terms; if that provider is a
  cloud service, the cloud-engine terms below apply.

WHEN YOU SELECT A CLOUD AI ENGINE (Claude CLI, Claude API, OpenAI, Gemini, or
opencode configured with a cloud provider), the Software transmits your
engagement context to that provider on each request. This may include: target
hostnames, IP addresses, service banners, command output, tool findings,
credentials captured during the engagement, and the text of any prompt you send.
Credentials stored in the OS keychain are not sent to AI providers
automatically, but their plaintext may appear in command output or other
engagement context that is sent. If your engagement scope or contract prohibits
sending engagement data to a third-party processor, choose the Local LLM engine
and do not use the AI operator.

**AI operator engine.** The OpenAI, Gemini, and Local LLM engines power chat,
output explanations, and report drafting only. They do not run the AI operator
or the Software's other agent features, such as automated evidence screenshots.
When any engine other than opencode is selected, those features run through the
Claude CLI and send engagement context to Anthropic, EVEN IF YOU HAVE SELECTED
THE LOCAL LLM ENGINE. When opencode is selected, the main agent runs through
opencode and sends engagement context to the model provider you have configured
there, but helper agents that it starts and automated evidence screenshots still
run through the Claude CLI and send engagement context to Anthropic.

**Software versions.** This Section describes version 0.7 and later of the
Software. In earlier versions, the opencode engine is not available, the AI
operator always runs through the Claude CLI, and the Local LLM engine also
accepts an address on your private network, in which case your engagement
context is sent to that computer.

**AI operator actions.** The Software's AI operator can run tools and commands
on your behalf. By default it asks for your approval before each shell command
it runs. Browser actions, finding validators, and MCP servers that you add do
not ask for approval in this way, and in versions before 0.7 neither do helper
agents that the AI operator starts. If you turn on automatic execution, it may
run commands without asking each time. You are responsible for every command the
Software runs at your direction, including commands run automatically, and for
keeping that activity within your authorized scope.

AI output is non-deterministic and may be incomplete, incorrect, or fabricated
("hallucinated"). The Software's AI agent may misclassify findings, miss
vulnerabilities, suggest commands that fail or have unintended effects, or
generate report text that is factually wrong. You must independently verify any
AI-generated finding, command, or report section before relying on it for any
compliance, remediation, notification, legal, or contractual purpose. Licensor
disclaims all responsibility for AI output content and for any third-party AI
service's availability, accuracy, latency, cost, billing, terms, or
data-handling practices. You are responsible for any fees a third-party AI
provider charges.

## 7. Warranty Disclaimer

THE SOFTWARE IS PROVIDED "AS IS" AND "AS AVAILABLE," WITH ALL FAULTS, AND
WITHOUT WARRANTY OF ANY KIND. LICENSOR DISCLAIMS ALL WARRANTIES, WHETHER
EXPRESS, IMPLIED, OR STATUTORY, INCLUDING WITHOUT LIMITATION ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, TITLE, NON-INFRINGEMENT,
ACCURACY, OR QUIET ENJOYMENT, AND ANY WARRANTIES ARISING FROM COURSE OF DEALING,
USAGE, OR TRADE PRACTICE.

NO ADVICE OR INFORMATION OBTAINED FROM LICENSOR OR THROUGH THE SOFTWARE WILL
CREATE ANY WARRANTY NOT EXPRESSLY STATED IN THIS AGREEMENT.

## 8. Limitation of Liability

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, IN NO EVENT WILL LICENSOR BE
LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, EXEMPLARY, OR
PUNITIVE DAMAGES, INCLUDING WITHOUT LIMITATION LOST PROFITS, LOST REVENUE, LOST
DATA, BUSINESS INTERRUPTION, OR LOSS OF GOODWILL, ARISING OUT OF OR RELATED TO
THIS AGREEMENT OR YOUR USE OF (OR INABILITY TO USE) THE SOFTWARE, WHETHER IN
CONTRACT, TORT (INCLUDING NEGLIGENCE), OR ANY OTHER LEGAL THEORY, AND EVEN IF
LICENSOR HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

LICENSOR'S TOTAL CUMULATIVE LIABILITY UNDER THIS AGREEMENT WILL NOT EXCEED THE
GREATER OF (A) THE TOTAL AMOUNT YOU PAID FOR THE SOFTWARE IN THE TWELVE (12)
MONTHS PRECEDING THE EVENT GIVING RISE TO LIABILITY, OR (B) FIFTY U.S. DOLLARS
(US $50).

Some jurisdictions do not allow the exclusion or limitation of certain damages,
so portions of this section may not apply to you.

## 9. Indemnification

You will defend, indemnify, and hold harmless Licensor and its affiliates,
officers, employees, and agents from and against any third-party claim, demand,
suit, or proceeding, and all related damages, settlements, costs, and reasonable
attorneys' fees, arising out of or related to: (a) your use or misuse of the
Software; (b) your violation of this Agreement; or (c) your violation of any law
or any right of any third party in connection with your use of the Software.

## 10. Term and Termination

This Agreement is effective on the date you first install or use the Software
and continues until terminated. License durations are as follows:

- A **Free Trial** license terminates automatically when its three-day
  evaluation period ends.

- A **Personal**, **Consultant**, or **Team** license lasts for the year you
  have paid for. A Stripe subscription renews automatically each year until you
  cancel, and a cryptocurrency purchase ends one (1) year after purchase (see
  Section 1). When a license ends, the Software stops functioning until you
  renew or activate a new license. Expiry is not termination for breach, and
  your engagement data on your device is not deleted.

Your rights under this Agreement will also terminate automatically and without
notice if you materially breach any of its terms, including using a Personal
license for commercial purposes. Upon termination, you must immediately cease
all use of the Software and destroy or delete all copies in your possession or
control. Sections 2, 4, 7, 8, 9, 11, and 12-14 survive termination.

## 11. Export Controls and Sanctions

The Software may be subject to United States export controls and trade
sanctions. You will comply with all applicable export and re-export
restrictions, including those of the U.S. Export Administration Regulations
(EAR) and the U.S. Office of Foreign Assets Control (OFAC). You may not use,
export, or re-export the Software to (or for use by) any person, entity, or
country that is subject to a U.S. or U.N. embargo, sanctions list, or
denied-party designation.

## 12. Governing Law and Venue

This Agreement is governed by the laws of the State of California and applicable
United States federal law, without regard to conflict-of-laws principles. The
exclusive venue for any dispute arising out of or relating to this Agreement,
the Software, or the Extension will be the state or federal courts located in
the State of California, and you consent to the personal jurisdiction of those
courts. This Section controls over any dispute-resolution terms on Licensor's
website, including the site Terms of Service. The U.N. Convention on Contracts
for the International Sale of Goods does not apply.

## 13. Entire Agreement; Updates

This Agreement, together with any order form or invoice referencing it,
constitutes the entire agreement between you and Licensor regarding the Software
and supersedes all prior or contemporaneous agreements, proposals, or
representations, whether oral or written. Licensor may update this Agreement
from time to time by posting a revised version at
https://threatstrike.ai/eula.html; the revised Agreement will apply to any new
version of the Software you install or use after the update.

## 14. Severability; Assignment

If any provision of this Agreement is held to be unenforceable, that provision
will be modified only to the extent necessary to make it enforceable, and the
remaining provisions will continue in full force and effect. You may not assign
or transfer this Agreement or any rights under it without Licensor's prior
written consent. Licensor may freely assign this Agreement.

## 15. ThreatStrike Shield Browser Extension (Free and Pro)

ThreatStrike Shield is a browser extension for Chromium-based browsers (Chrome,
Brave, Edge) and Firefox-based browsers (Firefox, LibreWolf), distributed
through the Chrome Web Store and Firefox Add-ons (the "Extension"). The
Extension is separate from the licensed Legion Software. It has a free tier and
an optional paid upgrade, "Shield Pro," which unlocks additional features inside
the same Extension.

**Free tier.** The free tier includes all of the Extension's phishing and
malicious-URL protection, including blocklists, link-hover warnings, the block
page, the login-form guard, look-alike and brand-impersonation detection, the
clipboard guard, session-recorder detection, the toolbar warning badge, and the
optional VirusTotal "Scan link" and "Report" features. The free tier does not
require a license key, activation, payment, or registration, and it is not a
trial: it does not expire. Subject to this Agreement, Licensor grants you a
free, worldwide, non-exclusive, revocable license to install and use the free
tier of the Extension for personal or commercial purposes. Open-source
components included in the Extension are additionally governed by their
respective open-source licenses, which control over this Agreement as to those
components.

**Shield Pro license grant.** Shield Pro is a one-time purchase of US $1.99. It
is not a subscription, there is no recurring charge, and it does not expire.
Subject to your payment and your compliance with this Agreement, Licensor grants
you a personal, non-exclusive, non-transferable, non-sublicensable, revocable
license to use the Shield Pro features of the Extension in up to five (5)
browsers at the same time. "Personal" means each key is for one person: you may
use it in your own browsers, including browsers you use for work. Commercial use
is permitted, and a business may buy Shield Pro for its staff, but it needs one
key per person; a key may not be shared among different people. Shield Pro
features currently include Behavior Guard, session-recorder blocking, link
reveal, the domain-age check, download guard, tab lock, and the weekly Pro
report; the features available at any time are those described in the Extension.

- **Seats.** Each browser in which Shield Pro is active uses one of your key's
  five seats. You may remove Shield Pro from a browser (Settings → Pro → Remove)
  to free its seat for another browser. If all seats are in use, the Extension
  may let you move the oldest seat on your key to a new browser, a limited
  number of times (currently three (3) times in any thirty (30) day period).

- **License key and automatic activation.** Shield Pro does not use an account
  or password. The Extension creates a random install identifier (a 128-bit
  random value that is not derived from your hardware, your identity, or your
  browsing) and attaches it to your purchase, so Shield Pro switches on
  automatically in the browser you bought it from. Licensor also issues a
  license key (in the form SHIELD-XXXX-XXXX-XXXX-XXXX), which is emailed to the
  address you give at checkout and can be viewed in the Extension's Settings →
  Pro screen. Entering the key in another browser activates Shield Pro there and
  uses one seat.

- **Validation.** The Extension re-checks your key with Licensor's licensing
  service about once a day and when you open its settings or popup, and Shield
  Pro features that use Licensor's servers also confirm the key when you use
  them. Being offline does not switch Shield Pro off; a response from the
  licensing service that the key has been revoked, or that the browser's seat
  has moved to another browser, does. The data involved is described in our
  [Privacy Policy](https://threatstrike.ai/privacy-policy.html).

**Payments.** Shield Pro purchases are processed by Licensor's third-party
payment processors, not by Licensor. Card payments and the other payment methods
Stripe's checkout offers (such as Apple Pay, Google Pay, and Link) are processed
by Stripe. Cryptocurrency payments for Shield Pro are processed by NOWPayments.
The processor's own checkout, billing, and refund terms apply to your purchase
in addition to this Agreement. Licensor never receives your full card number or
wallet credentials. For a cryptocurrency payment, your license key is issued
only after the processor reports the payment as confirmed, which can take
several minutes; partial or underpaid payments do not unlock Shield Pro.

**Refunds and chargebacks.** If you are not satisfied with a card purchase of
Shield Pro, you may request a full refund within fourteen (14) days of purchase
by emailing [security@threatstrike.ai](mailto:security@threatstrike.ai) with
your license key or the email address you used at checkout. When a card payment
for Shield Pro is refunded (in whole or in part), or a chargeback or payment
dispute is opened, the associated license key is revoked automatically: Shield
Pro features that use Licensor's servers stop working for that key within
minutes, and Shield Pro switches off in each browser at its next license check,
which happens at least once a day. Cryptocurrency payments are final and
non-refundable, except where a refund is required by applicable law. Nothing in
this Section limits any rights you have under consumer-protection laws that
cannot be waived by contract.

**License key restrictions.** You will not sell, resell, rent, transfer, give
away, or publish a Shield Pro license key; share a key so that it is used in
more browsers than its seat limit; or circumvent, disable, tamper with, or
attempt to defeat the Extension's licensing, token verification, seat-limit, or
seat-moving mechanisms, including by modifying the Extension to unlock Shield
Pro features without a valid key. You will not use a key you are not authorized
to use. Licensor may revoke any key that is shared beyond its seat limit,
obtained fraudulently, refunded or charged back, or otherwise used in breach of
this Agreement.

**Server-dependent features; changes and discontinuation.** Some Shield Pro
features rely on Licensor's servers: activating Shield Pro in a browser,
re-checking your key, and removing it from a browser; the domain-age check (on
pages with password or payment-card fields, in the popup, and for risky
downloads); and resolving short links (for example, bit.ly links) for link
reveal. Other Shield Pro features, such as Behavior Guard, session-recorder
blocking, download guard (apart from its domain-age lookup), tab lock, the
weekly Pro report, and local decoding of redirect wrappers, run inside your
browser. Licensor does not guarantee that its servers will be available at all
times, and may change, improve, replace, or remove individual Shield Pro
features in updates to the Extension. While Licensor's servers are unavailable,
server-dependent features will not work, but Shield Pro features that run inside
your browser continue to work in browsers where Shield Pro is already active. If
Licensor decides to discontinue Shield Pro or its licensing service permanently,
Licensor will post a notice on its website at least thirty (30) days in advance
and will make reasonable efforts to release a final update of the Extension that
keeps the features that run inside your browser available to existing Shield Pro
purchasers without the licensing service. Because Shield Pro is a one-time
purchase and not a subscription, a change to or removal of an individual feature
does not by itself entitle you to a refund, except as stated in the refund
policy above or where required by applicable law.

**No guarantee of safety.** The Extension, including Shield Pro, is provided "AS
IS." No security tool can detect every threat. The Extension relies on
heuristics, third-party blocklists, and public domain-registration data that are
necessarily incomplete and that produce both false positives and false
negatives. It may fail to detect a malicious, phishing, scam, crypto-mining,
wallet-draining, card-skimming, or session-recording page or a harmful download,
and it may warn about or block a legitimate one. A domain's registration date
may be missing or inaccurate, and a short link's destination may change after it
has been revealed. Tab lock is a convenience feature and is not a substitute for
locking your device. The Extension is one layer of defense, not a guarantee of
safety, and is not a substitute for safe browsing practices or your own
judgment. You remain solely responsible for your browsing, download, and payment
decisions.

**Application of these terms.** Sections 2, 4, 7, 8, 9, 11, 12, 13, and 14 apply
to the Extension, both the free tier and Shield Pro, to the same extent they
apply to the Software, and references to the "Software" in those Sections
include the Extension. In particular, the warranty disclaimer in Section 7 and
the limitation of liability in Section 8 apply to the Extension, and for the
purposes of Section 8 the amount you paid is the amount you paid for Shield Pro.
The Legion license types, prices, seat counts, trial, renewal, refund terms, and
annual expiry described in Sections 1 and 10 do not apply to the Extension;
Shield Pro licensing, activation, and seats are governed by this Section 15.
Your Shield Pro license ends if Licensor revokes your key under this Section or
if your rights terminate under Section 10.

## 16. Contact

Questions about this Agreement may be sent to:
[security@threatstrike.ai](mailto:security@threatstrike.ai)

For the related Privacy Policy and Site Terms of Service, see the [separate
document](https://threatstrike.ai/privacy-policy.html).
