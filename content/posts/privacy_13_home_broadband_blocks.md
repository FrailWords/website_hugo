---
title: "Privacy - 13 - What Home Broadband Blocks in Delhi"
date: "2026-12-22T00:00:00+05:30"
tags: ['privacy', 'india', 'censorship', 'dns', 'isp']
image: "/images/home-broadband-blocks-og.png"
---
<br />

I was trying to open Vimeo at home recently. It just wouldn't load.

{{< figure size="narrow" src="/images/home-broadband/opening.svg" alt="You sit at your laptop asking why Vimeo won't load. The browser shows vimeo.com with a loading spinner that never stops" >}}

Vimeo has some of the best independent videos around. It has short films, animation and documentaries.

My home broadband in Delhi is Excitel. It turns out Excitel blocks Vimeo. No message said the site was blocked, or why.

So I wanted to find out:

- what else Excitel blocks
- whether other broadband providers block the same websites
- who decides what gets blocked
- how to get around these blocks
- what this means for all of us

Together with Claude, I wrote a small script. The script checks the million most popular websites on my Excitel connection.

I then compared my results with [*Poisoned Wells*][1]. *Poisoned Wells* is a study by Karan Saini at Georgia Tech. The study checked six Indian broadband providers between March and September 2025, and came out in March 2026.

## In Short

{{< figure size="narrow" src="/images/home-broadband/in_short.svg" alt="About 2,000 of the top million websites are blocked on Excitel. 9 of 11 everyday websites in this post aren't on the 2025 study's list. 4 blocks the public record doesn't explain. One setting, a different DNS server, got past every block I tried" >}}

The numbers come from my scan and the [*Poisoned Wells* list][15]. Requests to block a website are confidential under [Rule 16][3].

{{< figure size="narrow" src="/images/home-broadband/what_would_help.svg" alt="What would help: a clear page that says a website is blocked and why, a public list of block orders, and a way to check a block and lift it when there's no order" >}}

The Department of Telecommunications already has a [public page for blocks ordered by courts][13]. [SFLC.in's case against Rule 16][5] in the Supreme Court asks for some of the rest.

## How a Website Opens at Home

At home, everything you open online goes through your broadband provider.

{{< figure size="narrow" src="/images/home-broadband/request_path.svg" alt="A request goes from your laptop to your home router, then to Excitel, and then to Vimeo" >}}

In Delhi, home broadband providers include Airtel, Jio, ACT, MTNL and Excitel. Mine is Excitel. So every website I open at home passes through Excitel first.

Many neighbourhoods also have small local providers. I didn't measure any of them. So this post doesn't cover them.

Computers on the internet find each other by numbers called *IP addresses*. One of Vimeo's IP addresses is 162.159.138.60.

The *Domain Name System*, or *DNS*, turns a name like vimeo.com into that IP address. A computer that answers "where is this website?" is called a *DNS server*.

{{< figure size="narrow" src="/images/home-broadband/dns_lookup.svg" alt="The laptop asks Excitel's DNS server where vimeo.com is, and the DNS server answers with Vimeo's IP address" >}}

Your laptop asks a DNS server first. Only after the answer comes back can the laptop open Vimeo.

At home, your laptop usually asks your broadband provider's DNS server. Nobody has to set this up. The home router passes every question to the provider on its own.

So your broadband provider tells your laptop where every website is.

### A DNS Lookup, Line by Line

A tool called `dig` asks a DNS server the same question a laptop asks. Here I asked 1.1.1.1, a public DNS server run by Cloudflare. The output is shortened.

```text
$ dig vimeo.com @1.1.1.1
vimeo.com.    113    IN    A    162.159.128.61
vimeo.com.    113    IN    A    162.159.138.60
```

- `A` means the answer is an IP address.
- vimeo.com has two IP addresses. The laptop can use either one.
- `113` is how long the answer is good for, in seconds. After that, the laptop asks again.

## How Excitel Blocks Vimeo

My laptop asks Excitel's DNS server where vimeo.com is. Excitel gives a different answer from a public DNS server.

{{< figure size="narrow" src="/images/home-broadband/two_answers.svg" alt="A public DNS server answers with Vimeo's real IP address and Vimeo opens. Excitel's DNS server answers with 139.5.241.93, a different server, and Vimeo never loads" >}}

A public DNS server, like Cloudflare's 1.1.1.1, gives Vimeo's real IP address. Excitel gives 139.5.241.93 instead, a different server that shows no page at all.

This kind of block is called *DNS blocking*. [*Poisoned Wells*][1] lists four ways to block a website, and DNS blocking is one of them:

{{< figure size="narrow" src="/images/home-broadband/four_ways.svg" alt="Between your laptop and the website, a provider can block in four places: a wrong DNS answer, refusing the website's IP address, reading the website's name (SNI) and cutting the connection, or showing its own blocked page for an HTTP request. Excitel uses the first" >}}

The *SNI* is the website's name, sent in plain text at the start of a secure https connection. Older http websites send the whole page request in plain text, so the provider can swap in its own page.

Providers don't all block in the same way. [*Poisoned Wells*][1] says "ISPs are free to choose and implement traffic filtering mechanisms according to their own technical abilities and operational needs".

I only measured DNS blocking on Excitel.

### Excitel's Answer, Line by Line

My home router passes the question on to Excitel. Here is the answer that comes back:

```text
$ dig vimeo.com @192.168.1.1
vimeo.com.                3  IN  CNAME  domain.block.excitel.in.
domain.block.excitel.in.  3  IN  A      139.5.241.93
domain.block.excitel.in.  3  IN  A      162.159.138.60
domain.block.excitel.in.  3  IN  A      162.159.128.61
```

- `CNAME` means "is another name for". So Excitel says vimeo.com is another name for `domain.block.excitel.in`.
- 139.5.241.93 is the server that blocks. The address block is registered to Piyush Networks, an Indian company, and Excitel's own network routes it.
- The last two IP addresses are Vimeo's real ones. Excitel's answer still has them.

### What the Blocking Server Does

- Over http, the server answers "301 Moved Permanently". It sends the browser back to http://vimeo.com/. So the browser goes round in a loop.
- Over https, the page never arrives. In my tests, the server usually closed the connection at once, and sometimes didn't reply at all.

## What Excitel Blocks

Vimeo isn't the only one. I checked the 100,000 most popular websites in the world on my Excitel connection. Excitel blocks at least 549 of them. Across the top million, Excitel blocks about 2,000, or about 2 in every 1,000 websites.

Excitel Broadband Private Limited has more than one DNS server, and the servers don't give the same answers. On 26 December 2026, I asked seven of them about the same 600 blocked websites.

| DNS server | Blocked of 600 |
|---|---|
| 103.56.228.140 | 400 |
| 103.56.229.130 | 398 |
| 103.56.229.153 | 398 |
| 103.56.228.254 | 393 |
| 205.254.187.18 | 367 |
| 103.56.229.131 | 318 |
| 139.5.241.15 | 0 |

My router's main DNS server is 205.254.187.18. For Medium and Vimeo, that server gives two answers at once: the block server's address and the website's real address. My phone then opened medium.com. So whether a blocked website opens on Excitel Broadband Private Limited depends on which server your connection uses.

Some are blocks you'd expect, like piracy, porn and betting sites. But some are services people use every day.

{{< figure size="narrow" src="/images/home-broadband/popular_blocks_per_isp.svg" alt="Blocked among the 100,000 most popular websites: MTNL 903, Airtel 772, Jio 735, YOU 674, Excitel 549, ACT 483, Connect 323" >}}

Four of the six providers in [*Poisoned Wells*][1] blocked more of the popular websites in 2025 than Excitel does now. The most popular websites change over time. The other providers' counts use the study's own popularity ranks. Excitel's count uses the ranks from December 2026.

{{< figure size="narrow" src="/images/home-broadband/everyday_blocks.svg" alt="Everyday websites blocked on Excitel, by kind: links (t.me, goo.gl, wa.link, linktr.ee), videos (vimeo.com), reading (medium.com, issuu.com), news (dawn.com), homes (housing.com) and travel (sbb.ch, saily.com). All but t.me and dawn.com are missing from the 2025 study's list" >}}

9 of these 11 websites aren't in the [*Poisoned Wells* list][15] of websites blocked by the other six providers in 2025. The other two were each blocked by at least one of the six.

### Addresses With and Without www

Many websites have two addresses, one with www and one without. Ideally, both should open. On Excitel, sometimes only one of the two is blocked:

| Website | Without www | With www |
|---|---|---|
| Vimeo | blocked | blocked |
| Vikatan | blocked | opens |
| Docker | sends you to the www address | blocked |

So typing vikatan.com fails, but www.vikatan.com opens. For Docker, neither address gets you to the website.

### When One Block Reaches Other Websites

Some websites are blocked because of where they're hosted. *Pantheon* is a company that hosts websites for other organisations. Many of those websites have a second name behind the scenes that ends in pantheonsite.io.

Excitel blocks every name I tried that ends in pantheonsite.io, even one I made up. So websites that depend on those names are blocked too:

- www.docker.com, a tool for software developers
- www.unwomen.org, the UN's organisation for women
- www.guggenheim.org, the museum in New York
- www.parkinson.org, a charity for people with Parkinson's disease
- www.ithaca.edu and www.unlv.edu, two American universities

I found 20 websites like this among the 100,000 most popular. The other 14 are www.atlanticcouncil.org, www.baa.org, www.davidson.edu, www.discoveryeducation.com, www.georgiaaquarium.org, www.kettering.edu, www.mallofamerica.com, www.maryville.edu, www.penguinrandomhouse.ca, www.principal.cl, www.saic.edu, www.uccs.edu, www.ufcespanol.com and www.verint.com.

I don't know why Excitel blocks pantheonsite.io.

## Who Decides What Gets Blocked

*I'm not a lawyer. This section is my reading of the public documents linked here, and it isn't legal advice.*

The central government can order a website blocked under [Section 69A of the IT Act][2]. Courts can order blocks too, and [Rule 10 of the Blocking Rules][3] covers how those orders are carried out.

{{< figure size="narrow" src="/images/home-broadband/block_order_path.svg" alt="A cartoon in four panels: a ministry asks for a block, a committee looks at the request, the IT Secretary approves it, and the order goes to providers. At the end, you sit at your laptop and usually don't see the order, because Rule 16 asks for strict confidentiality. A court can also order a block, and that order goes to the IT Secretary without going through the committee. Emergency blocks can start before the committee looks at them" >}}

Section 69A allows a block only for a few reasons:

- the sovereignty and integrity of India
- defence and the security of the State
- friendly relations with other countries
- public order
- preventing "incitement to the commission of any cognizable offence relating to above"

A *cognizable offence* is generally one where the police can arrest someone without a warrant.

[Rule 16][3] of the blocking rules says "strict confidentiality shall be maintained regarding all the requests and complaints received and actions taken thereof".

In 2015, the [Supreme Court kept the blocking law][4] in place. One reason it gave is that every order has to write down why a website is blocked, so anyone affected can challenge the block in court. My understanding is that an order nobody can read is much harder to challenge.

In 2025, the digital rights group [SFLC.in went to the Supreme Court][5] to challenge Rule 16. The court has issued a notice to the government.

Providers have a rule of their own too. *Net neutrality* means a provider has to treat everything on the internet the same way. The internet provider licence was [amended to include it in May 2019][7]. The [standard licence][6] says a provider "shall not engage in any discriminatory treatment of content", and it names blocking as one example.

The licence lists a few exceptions, such as court orders, government directions, grave public emergencies and network security. An exception has to be "proportionate, transient and transparent". I couldn't confirm which licence Excitel holds.

{{< figure size="narrow" src="/images/home-broadband/provider_risk.svg" alt="Under Section 69A, a provider that ignores a block order faces up to seven years in prison. Section 69A doesn't mention a provider that blocks with no order" >}}

If a provider ignores a block order, the [blocking law][2] allows up to seven years in prison. Section 69A doesn't mention a provider that blocks too much. Other laws or rules might.

## Blocks the Public Record Doesn't Explain

The government [ordered Vimeo blocked][8] in December 2014, and [said it would unblock][9] Vimeo in early January 2015.

{{< figure size="narrow" src="/images/home-broadband/vimeo_timeline.svg" alt="Vimeo was ordered blocked in December 2014 and the unblock was announced in January 2015. In 2025 it was not found blocked on six other providers, and in December 2026 Excitel still blocks it" >}}

Most of the other 31 websites from the 2014 order open on Excitel. When I checked, [Vimeo's own help page][10] listed only China and Indonesia as countries that block Vimeo.

{{< figure size="narrow" src="/images/home-broadband/block_outlives.svg" alt="Vimeo's unblock was announced in 2015, a court said to allow access to Vikatan in 2025, the IT Ministry had no record of an order for Linktree, and no order was found for Medium. Excitel blocks all four names today, and for Vikatan only the short name" >}}

The public record doesn't explain three more of Excitel's blocks:

- **Vikatan.** In 2025, a [court told the government to allow access][12] once a cartoon was temporarily taken down. On Excitel, www.vikatan.com opens, but the short name vikatan.com is still blocked.
- **Linktree.** In August 2025, Linktree was [briefly blocked on Jio, ACT and other providers][16]. The IT Ministry said it had no record of an order. An unnamed telecom official [said a security agency had ordered the block][11]. Linktree came back for most users that month.
- **Medium.** In October 2025, Medium was [blocked for some Airtel and Jio users][11], while other Airtel users could still open it. MediaNama found no public order.

Excitel still blocks all four names today.

## How to Get Past the Blocks

*Some blocks may come from a court or government order. I don't know what the law says about getting past those, so please check before you do.*

The blocks I found are all in the answers from Excitel's DNS server. So if your laptop asks a different DNS server, these blocks go away.

{{< figure size="narrow" src="/images/home-broadband/getting_past.svg" alt="Before: with Excitel's DNS server, Vimeo never loads. After: with the DNS setting changed to 1.1.1.1, Vimeo opens" >}}

I tried this on my Excitel connection. I asked Cloudflare's 1.1.1.1 and Google's 8.8.8.8 about vimeo.com, medium.com, t.me and linktr.ee. Both gave the real IP addresses for all four, and Vimeo opened.

Two public DNS servers are easy to remember: 8.8.8.8 from Google and 1.1.1.1 from Cloudflare. Either one is enough. You can also add both, so one is there if the other is down.

You can change the DNS server in any one of these places:

- **On your home router.** Set the DNS server to 8.8.8.8, 1.1.1.1 or both. Most devices at home then ask that server instead of Excitel's.
- **On an Android phone.** Go to Settings, then Network & internet, then Private DNS. Choose "Private DNS provider hostname" and enter `dns.google` or `one.one.one.one`. Some phone makers put this menu in a slightly different place.
- **On an iPhone.** Go to Settings, then Wi-Fi, and tap the "i" next to your home Wi-Fi. Tap Configure DNS and change Automatic to Manual. Remove the servers already listed, add `8.8.8.8`, `1.1.1.1` or both, and tap Save.
- **On a Mac.** Go to System Settings, then Network. Choose Wi-Fi, click Details, then DNS. Click the add button under DNS Servers, enter `8.8.8.8`, `1.1.1.1` or both, and click OK.
- **On Windows 11.** Go to Settings, then Network and Internet, and choose your Wi-Fi. Next to "DNS server assignment", click Edit. Change Automatic to Manual, turn on IPv4, enter `8.8.8.8` or `1.1.1.1`, and click Save.
- **In Chrome.** Go to Settings, then Privacy and security, then Security, and turn on "Use secure DNS". Pick Cloudflare or Google as the provider, because the automatic setting can keep using Excitel's DNS server. Firefox has a similar setting called DNS over HTTPS.

The iPhone steps only change the Wi-Fi network you're on. The menus here come from the help pages of [Google][17], [Cloudflare][18] and [Apple][19].

Changing the DNS server only gets past DNS blocking. A provider that blocks by the website's name or IP address can still stop the website. For those blocks, you need a VPN.

### What I Tested on Excitel

| | What came back on Excitel |
|---|---|
| Excitel's DNS server | the block server, 139.5.241.93 |
| 1.1.1.1 and 8.8.8.8 | the real IP addresses |
| DNS over HTTPS (Cloudflare) | the real IP addresses |
| DNS over TLS (Cloudflare) | a working encrypted connection |

- Some providers quietly take every DNS question and answer it themselves, whichever server you asked. To check for this, I asked 192.0.2.1, an address that no DNS server uses. The question timed out, so Excitel doesn't do this today.
- Plain DNS to 1.1.1.1 isn't encrypted. Excitel could start answering it at any time. DNS over HTTPS and DNS over TLS are encrypted, so a provider can't change the answer without being noticed.

## What This Means for All of Us

{{< figure size="narrow" src="/images/home-broadband/same_street.svg" alt="Two homes on the same street. On Excitel in 2026, a goo.gl short link, a Telegram group link, a wa.link chat link, a magazine on issuu.com, Swiss trains on sbb.ch and a film on Vimeo are all blocked. None of the six was found blocked on Airtel or Jio in 2025" >}}

Two people on the same street can see a different internet, just because they pay different providers. In the [*Poisoned Wells* data][15] from 2025, none of these six was found blocked on Airtel or Jio.

From here on, this is my opinion, based on the sources above.

When one of these links fails, I think most people assume the website is down or their Wi-Fi is acting up. They try again later and then give up.

{{< figure size="narrow" src="/images/home-broadband/two_possibilities.svg" alt="Why does Excitel block these? Either a secret order exists and Excitel follows it, so the secrecy hides it, or there's no order at all and Excitel blocks anyway, which the licence may not allow. Either way, nobody outside can tell" >}}

Section 69A has a penalty for ignoring a block order, and doesn't mention blocking too much. So once a block is in place, I think a provider has little reason to remove it.

Changing the DNS server takes a minute, if you know what DNS is. So these blocks mostly stop the people who know the least about how the internet works.

---

*This post is part of my ongoing Privacy series. Previously: [Theatre of Authentication][14] looked at what an OTP actually approves.*

---

**References**

1. [Poisoned Wells: Examining the scale of DNS censorship in India, Karan Saini, March 2026][1]
2. [Section 69A, Information Technology Act 2000][2]
3. [Blocking Rules 2009, G.S.R. 781(E)][3]
4. [Shreya Singhal v. Union of India, Supreme Court, 2015][4]
5. [SFLC.in challenges Rule 16 of the Blocking Rules in the Supreme Court][5]
6. [Unified Licence, ISP chapter, clause 502.3][6]
7. [Lok Sabha Unstarred Question 2411, 21 December 2022][7]
8. [DoT order to block 32 URLs, 17 December 2014 (copy hosted by CIS India)][8]
9. [BBC: India unblocks Vimeo, Dailymotion and two other websites][9]
10. [Vimeo availability and regional restrictions][10]
11. [MediaNama: Medium blocked in India at the ISP level][11]
12. [The Hindu: Madras High Court on the Vikatan website][12]
13. [DoT: blocking instructions to ISPs under court orders][13]
14. [Theatre of Authentication][14]
15. [Poisoned Wells data: DNS measurements by ISP][15]
16. [MediaNama: Linktree blocked in India][16]
17. [Google: set up Google Public DNS][17]
18. [Cloudflare: set up 1.1.1.1][18]
19. [Apple: change DNS settings on Mac][19]

[1]: <https://dnsblocks.in> "Poisoned Wells"
[2]: <https://www.meity.gov.in/static/uploads/2024/10/1d131885a32a55ddd3a91c5e93d373af.pdf> "Information Technology Act 2000"
[3]: <https://www.meity.gov.in/static/uploads/2024/10/91f628cb778f94e76df356bc3fd3ac60.pdf> "Blocking Rules 2009"
[4]: <https://api.sci.gov.in/jonew/ropor/rop/all/250446.pdf> "Shreya Singhal v. Union of India"
[5]: <https://sflc.in/sflc-in-challenges-rule-16-of-the-blocking-rules-2009-in-the-supreme-court/> "SFLC.in on Rule 16"
[6]: <https://www.saras.gov.in/main/License%20Agreement/Unified%20Licence.pdf> "Unified Licence"
[7]: <https://www.sansad.in/getFile/loksabhaquestions/annex/1710/AU2411.pdf?source=pqals> "Lok Sabha Unstarred Question 2411"
[8]: <https://cis-india.org/internet-governance/resources/2014-12-17_DoT-32-URL-Block-Order.pdf/view> "DoT order, 17 December 2014"
[9]: <https://www.bbc.com/news/technology-30656298> "BBC, January 2015"
[10]: <https://help.vimeo.com/hc/en-us/articles/18332106845329-Vimeo-availability-and-regional-restrictions> "Vimeo help"
[11]: <https://www.medianama.com/2025/10/223-medium-blocked-india-isp-level/> "MediaNama, October 2025"
[12]: <https://www.thehindu.com/news/national/tamil-nadu/unblock-ananda-vikatan-website-once-it-temporarily-removes-cartoon-on-pm-modi-madras-high-court-directs-ib-ministry/article69297187.ece> "The Hindu, March 2025"
[13]: <https://dot.gov.in/blocking-notificationsinstructions-internet-service-licensees-under-court-orders> "DoT blocking instructions"
[14]: </posts/privacy_12_theatre_of_authentication/> "Theatre of Authentication"
[15]: <https://github.com/qurbat/dnsblocks.in/tree/main/data#raw-dns-measurements-by-isp> "Poisoned Wells data"
[16]: <https://www.medianama.com/2025/08/223-linktree-blocked-india-meity-takedown-order/> "MediaNama, August 2025"
[17]: <https://developers.google.com/speed/public-dns/docs/using> "Google Public DNS"
[18]: <https://developers.cloudflare.com/1.1.1.1/setup/> "Cloudflare 1.1.1.1 setup"
[19]: <https://support.apple.com/guide/mac-help/change-dns-settings-on-mac-mh14127/mac> "Apple Mac User Guide"
