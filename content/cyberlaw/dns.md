---
layout: default
title: Regulating the Domain Name System
parent: Governing the Internet
nav_order: 80
---


# Regulating the Domain Name System
{: .no_toc }

1. Table of Contents
{:toc}

## Chapter Overview

This Chapter explains how the Domain Name System (DNS) translates human-readable domain names into IP addresses, how domain names are structured and allocated globally and within the Australian .au namespace, and how domain name disputes are resolved under the UDRP and auDRP. It also examines when registering or using a domain name, website, or metatag infringes registered trade mark rights or constitutes passing off or misleading and deceptive conduct under Australian law.

## Domain Names

DNS stands for Domain Name System ('DNS'). The DNS translates a domain name, which is the text you type into a web browser to access a website, such as facebook.com, google.com, or qut.edu.au, into its corresponding IP address. This IP address is a unique series of numbers assigned to each device on the Internet. For example, one of facebook.com's IPv4 addresses is '173.252.120.6'. There are two versions of IP addresses in use: IPv4 and IPv6. IPv4 addresses, like the one mentioned above, consist of four groups of numbers separated by periods. However, the central IANA IPv4 address pool (and APNIC's regional pool) reached exhaustion in 2011, driving the transition to IPv6, which uses a longer address format such as '2401:db00:21:7007::1000'. Since domain names are relatively simple and consist of easy-to-remember words, the Domain Name System plays a crucial role in making the internet more accessible to users by converting these user-friendly domain names into the numerical IP addresses that computers use to identify each other on the network.

### The Domain Name Structure

Domain names, like _qut.edu.au_, have three main levels:

* Top-level domain (TLD) – e.g. '.au'
* Second-level domain (2LD) – e.g. '.edu'
* Third-level domain (3LD) – e.g. 'qut'

### Types of Domain Names

At the top of the DNS hierarchy is the root zone file, administered by the Internet Assigned Numbers Authority (IANA), having transitioned from US Department of Commerce (NTIA) oversight to the global multistakeholder community via ICANN and Public Technical Identifiers (PTI) on 1 October 2016. The root zone file contains a list of the names and numeric IP addresses of the authoritative DNS root name servers for all the top level domains published to the internet by 13 root name servers at more than 80 locations in 34 countries, maintained by a variety of organisations. Root name servers contain information about the name servers of all the top level domains (TLDs) and country code top level domains (ccTLDs), redirecting internet traffic to the name server for the relevant TLD or ccTLD as indicated in the domain name. Verisign Global Registry Services maintains the primary root server, called “a.root-servers.net”, and copies of its central database, the root zone file, are stored on each of the 12 additional root servers.

The root name servers are computers that maintain the authoritative list of top-level domain names and contain pointers to other computers holding directories of domains at the second, third, and subsequent levels of the hierarchy. The root name servers answer queries from other parts of the DNS, but no general internet traffic passes through them. If a name server receives a query for which it does not have any information, it forwards the query to a root name server, which then answers with a referral to the authoritative servers for the appropriate TLD or with an indication that no such TLD exists.

TLDs can be either generic (gTLD) or country codes (ccTLD). Generally, ccTLDs can only be used by companies that are established in that location or individuals located there. Examples of gTLDs are '.edu', '.com', '.org' and '.net'. ccTLDs include '.au', '.uk' and '.de'.

TLDs can be open, restricted or sponsored. Open TLDs (e.g. '.com' and '.net') can be used by anybody. In contrast, to register a restricted domain name (e.g. '.edu' and '.gov'), eligibility criteria must be met. Finally, sponsored domain names (e.g. '.museum', '.jobs') are only available to particular stakeholders. An organisation that sponsors the domain name is able to set rules about how these domains may be used.

### Registering A Domain Name In The .au ccTLD

*(Darren Brown's overview video on Domain Name Registration in Australia is unavailable.)*

All .au domain name licences are governed by the _.au Domain Administration Rules: Licensing_ (Policy No. 2019-01), which commenced on 12 April 2021 (replacing the former 2008-06 rules) and was updated on 24 March 2022 to introduce the .au direct namespace.[^auda_2019_01] A .au domain name licence may only be allocated to a person who satisfies the **Australian Presence** requirement (para 1.4, covering Australian citizens and permanent residents, Australian-registered companies and registrable bodies, registered business names, partnerships, trusts, incorporated associations, Australian trade mark owners or applicants, and related entities). Each domain name must satisfy syntactical requirements (including consisting of 2 to 63 characters using letters 'a–z', numbers '0–9', or hyphens, starting and ending with a letter or number, and avoiding hyphens in the third and fourth positions unless an internationalised domain name).

**.au direct Namespace (Second-Level .au)**

Since 24 March 2022 (with general availability opening in October 2022 after a priority allocation window for existing .au licensees), registrants may register domain names directly at the second level (such as 'example.au') under para 2.4.3.[^auda_direct] Any person satisfying the Australian Presence requirement may apply for a .au direct licence without commercial-entity status or name-match allocation restrictions.

**.com.au and .net.au Allocation Rules**

Under para 2.4.4, a person applying for a .com.au or .net.au licence must be a **Commercial Entity**, and the domain name applied for must be:

* a **Match** or **Acronym** of the person's company, business, statutory, or personal name (or of a related Australian body corporate, partnership, or trust);
* a **Match** of the person's Australian registered or pending trade mark; or
* a **Match** or **Synonym** of the name of a service the person provides, goods the person sells, an event the person registers or sponsors, an activity the person facilitates, teaches, or trains, or premises the person operates.

These objective Match, Acronym, and Synonym criteria replaced the former 'close and substantial connection' test. Where an applicant establishes Australian Presence solely by relying on an Australian trade mark, para 2.4.5 requires the domain name to be an **Exact Match** to the words that are the subject matter of that trade mark.

[^auda_2019_01]: auDA, [_.au Domain Administration Rules: Licensing_ (Policy No. 2019-01)](https://www.auda.org.au/au-domain-names/au-rules-and-policies/au-domain-administration-rules-licensing-2/).
[^auda_direct]: auDA, [_.au Direct Priority Allocation Process_](https://www.auda.org.au/au-domain-names/the-different-au-domain-names/au-direct-domain-names/au-direct-priority-allocation-process/).

### Care and Control

The Domain Name System comes under the coordination of the Internet Corporation for Assigned Names and Numbers, [ICANN](https://en.wikipedia.org/wiki/ICANN), a non-profit corporation based in California. ICANN coordinates global DNS identifiers and is a '[choke point](https://web.archive.org/web/20260306083546/https://techland.time.com/2010/12/03/wikileaks-domain-name-killed-and-why-it-wont-kill-wikileaks/)' for regulation (compare ISP-level site-blocking and notice-and-takedown mechanisms in [Copyright Safe Harbours](/cyberlaw/intermediaries_safe_harbours/)). The .au Domain Administration (auDA) administers the .au ccTLD. auDA contracts [Identity Digital Australia](https://www.auda.org.au/registrar-resources/the-au-registry/) to operate the .au registry, and accredits [31 registrars](https://www.auda.org.au/registrar-resources/list-of-au-accredited-registrars/) to offer registration services.

### Registering and Transferring Domain Names

Domain names are registered on a first-come, first-served basis. There is no general prohibition on registering domain names if a similar trade mark exists, and trade mark owners have no general right to own corresponding domain names. Further, there is no obligation on the registrar to consider whether the requested domain name infringes the rights of any third party. These factors mean that anybody eligible can apply to register an available domain name by entering a contract with an accredited registrar.

Under Policy No. 2019-01, a .au domain name licence may be registered or renewed for a licence period of **1, 2, 3, 4 or 5 years** (para 1.4), with ongoing renewal provided the registrant remains eligible. Once a licence expires, the registrant has a **30-calendar-day** renewal grace period before the domain name becomes available to the public on a first-come, first-served basis (paras 2.14.4–2.14.5). There are no limits on the number of domain names that an eligible person can register.

The former six-month transfer lock has been abolished: under paras 2.13.1–2.13.3 of Policy No. 2019-01, a registrant may transfer an unexpired licence through a registrar at any time, provided both parties satisfy applicable eligibility and allocation criteria and the licence is not subject to an active complaint, dispute resolution proceeding, or court proceeding.

## Domain Name Disputes

Prior to 1999 (and 2002 for '.au' namespaces), there was no dedicated administrative dispute resolution policy for domain names; resolving disputes required court proceedings for trade mark infringement, passing off, or contravention of the TPA. There is an apparent need for more straightforward, inexpensive procedures for resolving disputes between domain name registrants and third parties about entitlement to register and use domain names. A WIPO report in 1999 entitled _The Management of Internet Names and Addresses: Intellectual Property Issues_ recommended the introduction of mandatory and uniform procedures for resolving disputes about names registered in the gTLDs. Acceptance of this recommendation led to development of the Uniform Domain Name Dispute Resolution Policy (UDRP). This policy was approved by ICANN in October 1999 and entered into force on 1 January 2000.

Following its introduction in 2000, the UDRP rapidly became the international standard for resolving domain name disputes. The UDRP establishes procedures for dealing with disputes between a domain name registrant and a third-party complainant (i.e. a party other than the registrar) in cases where the domain name is identical or confusingly similar to the complainant’s trade mark and it is alleged that the domain name has been registered and is being used in bad faith.

The UDRP applies to disputes across [all ICANN-accredited gTLDs](https://www.wipo.int/amc/en/domains/gtld/), including legacy domains (.com, .org, .net, .biz, .info, .name) as well as over 1,200 new gTLDs delegated since 2012, through inclusion of the UDRP in ICANN Registrar Agreements. The UDRP is designed to protect existing trade marks by discouraging, and resolving disputes about, the abusive registration of trade marks as domain names. Where a domain name has been registered and used in bad faith, it can be cancelled or transferred to the trade mark owner.

The UDRP acknowledges that other avenues are available for resolution of trade mark-based domain name disputes between a registrant and third-party complainant. For example, disputes can be resolved by mutual agreement between the parties, arbitration, or proceedings in a court of competent jurisdiction.

### Types of Disputes

Disputes over who should have the rights to use a domain name can arise in many different ways, including:

* **Competing Claims**: between trade mark owners with competing claims. For example, we might imagine a dispute between Apple Corps (the Beatles' record company) and Apple Computer.

* **Cybersquatting**: involves the bad-faith, abusive registration and use of the distinctive trade marks of others as domain names, with the intention to profit from the goodwill associated with those trade marks, typically by offering the domain name for sale at a substantial profit (e.g. 'qant.as' registered in Samoa and 'westp.ac' in Ascension Island).

* **Typosquatting**: involves the registration of a deliberate misspelling of a popular domain name in order to divert trade or traffic (e.g. 'micrsoft.com').

* **Criticism Sites**: where a domain name is registered with the aim of criticising or commenting upon another person or company.

* **Reverse Domain Name Hijacking**: involves a complaint brought in bad faith by a third party against a domain name registrant in an attempt to deprive the registrant of a domain name it legitimately registered.

### Domain Name Disputes in Australia

Administrative dispute resolution procedures based on the UDRP have been adopted by the administrators of many ccTLDs, including the .au ccTLD. The .au Domain Administration (auDA) board[^audrp_proceedings] approved the _Dispute Resolution Working Party Report_ (June 2001) recommendations for a dispute resolution policy. It adopted the auDRP, which is based on the UDRP, and applies to all .au namespaces (now governed by Policy No. 2016-01).[^audrp_policy] The auDRP commenced on 1 August 2002 and provides a cheaper, faster alternative to litigation for resolving disputes between a registrant and another party claiming rights to the domain name. Complaints are submitted to an [auDA-approved dispute resolution provider](https://www.auda.org.au/au-domain-names/complaints-and-disputes/au-disputes/the-audrp-process/) and are heard by a panel of either 1 or 3 panellists. The approved auDRP providers are:

* **Resolution Institute**
* **World Intellectual Property Organisation (WIPO)**

[^audrp_proceedings]: auDA, [auDRP Proceedings Database](https://www.auda.org.au/au-domain-names/complaints-and-disputes/au-disputes/audrp-proceedings-database/).
[^audrp_policy]: auDA, [_.au Dispute Resolution Policy (auDRP)_ (Policy No. 2016-01)](https://www.auda.org.au/au-domain-names/au-rules-and-policies/au-dispute-resolution-policy-audrp-2016-01).

### Elements of a Dispute

Although the auDRP is modelled on the UDRP, their thresholds under paragraph 4(a) differ in two important respects:[^udrp_audrp]

Under [UDRP para 4(a)](https://www.icann.org/resources/pages/policy-2012-02-25-en), a complainant must prove:

* the domain name is identical or confusingly similar to a **trademark or service mark** in which the complainant has rights;
* the registrant has no rights or legitimate interests in respect of the domain name; and
* the domain name has been registered **and** is being used in bad faith (a **conjunctive** requirement).

Under [auDRP Schedule A para 4(a)](https://www.auda.org.au/au-domain-names/au-rules-and-policies/au-dispute-resolution-policy-audrp-2016-01), a complainant must prove:

* the domain name is identical or confusingly similar to **a name, trademark or service mark** in which the complainant has rights (covering company, business, statutory, trading, and personal names as well as trade marks);
* the registrant has no rights or legitimate interests in respect of the domain name; and
* the domain name has been registered **or** subsequently used in bad faith (a **disjunctive** requirement).

[^udrp_audrp]: ICANN, [Uniform Domain Name Dispute Resolution Policy](https://www.icann.org/resources/pages/policy-2012-02-25-en) para 4(a); auDA, [_.au Dispute Resolution Policy (auDRP)_ (Policy No. 2016-01)](https://www.auda.org.au/au-domain-names/au-rules-and-policies/au-dispute-resolution-policy-audrp-2016-01) sch A para 4(a).

#### Legitimate Interest

Paragraph 4(c) sets out examples of circumstances demonstrating rights or legitimate interests:

* bona fide offering of goods or services under the name;
* the registrant has been commonly known by the domain name; or
* a legitimate non-commercial or fair use of the domain name, without intent for commercial gain to misleadingly divert consumers or to tarnish the trade mark or service mark at issue.

#### Bad Faith

**Watch an [overview of the UDRP and the meaning of 'bad faith'](https://youtu.be/WFdUt9urNhs) by Josephine Hungerford**

Neither the UDRP nor the auDRP provides an exhaustive definition of 'bad faith', but both enumerate circumstances amounting to bad faith in paragraph 4(b):

* Domain name registered primarily for the purpose of selling, renting or otherwise transferring the domain name registration to the owner of the name, trade mark or service mark (or a competitor) for valuable consideration in excess of documented out-of-pocket costs;
* Domain name registered in order to prevent the owner of the name, trade mark or service mark from reflecting it in a corresponding domain name;
* Domain name registered primarily for the purpose of disrupting the business or activities of another person;
* By using the domain name, the registrant has intentionally attempted to attract, for commercial gain, internet users to the website by creating a likelihood of confusion with the complainant's name or mark; or
* Under **auDRP Schedule A para 4(b)(v)** specifically, any of the registrant's representations or warranties as to eligibility or third-party rights given on application or renewal are, or subsequently become, false or misleading in any manner.

Where the second registrant can establish a right and legitimate interest in the domain name under paragraph 4(c) of the UDRP (or auDRP), it is likely that the domain name has not been registered in bad faith. Circumstances which indicate that the domain name has not been registered in bad faith include the honest use of the domain name in connection with an offering of goods or services, the registrant of the second domain name being commonly known by the domain name or the legitimate and non-commercial use of the domain name without the intent to divert the consumer or tarnish the name or trademark in question.

### Domain Name Disputes in the United States

In the United States, the inadequacies of existing laws in dealing with cybersquatting led Congress to enact the _Anticybersquatting Consumer Protection Act 1999_ ("ACPA"), which amended the _Trademark Act of 1946_ (US) (the Lanham Act). The ACPA creates civil liability for the registration, trafficking in, or use of a domain name that is identical or confusingly similar to a distinctive trade mark or that dilutes a famous trade mark. It applies to personal names as well as distinctive and famous trade marks where the registration, trafficking in, or use of the domain name is done with a bad-faith intent to profit from the mark.

The ACPA sets out a non-exhaustive list of factors to be applied in determining, on a case-by-case basis, whether a domain name holder is acting in bad faith. Remedies under the ACPA include injunctions, forfeiture, cancellation or transfer of the domain name, recovery of profits and actual damages or, at the election of the trade mark owner, statutory damages of US$1,000 to US$100,000 per domain name.

### Examples of Domain Name Disputes

**The "sucks" cases – _Wal-Mart Stores, Inc. v. wallmartcanadasucks.com and Kenneth J. Harvey_ (WIPO Case No. D2000-1104)**

A domain name was registered as 'wallmartcanadasucks.com'. The panel held that this constituted protected critical expression and parodic commentary rather than cybersquatting. Cf the earlier decision in _Wal-Mart Stores, Inc. v. Walmartsucks and Walmarket Puerto Rico_ (WIPO Case No. D2000-0477).

**Celebrity Names**

In the dispute involving the domain name 'brucespringsteen.com', the panel observed that “the Internet is an instrument for purveying information, comment and opinion… and any attempt to curtail its use should be strongly discouraged”, and concluded that no cybersquatting was established (cf older decisions involving 'celinedion.com' and 'juliaroberts.com'). UDRP panels have continued to divide closely in this area depending on whether the site is genuinely non-commercial or misleadingly diverts traffic for commercial gain.

**_Facebook Inc. v. Callverse Pty Ltd_ (WIPO Case No. DAU2008-0007)**

The complainant was Facebook Inc. and the respondent was Callverse Pty Ltd (based in Australia). The disputed domain name 'facebook.com.au' was registered with NetRegistry Pty Ltd. Facebook owned numerous trade marks for the word FACEBOOK worldwide, including five Australian trade mark registrations, two of which predated commencement of the proceeding. The disputed domain name had originally been registered by Cocktail King Australia Pty Ltd in 2005 and was transferred to Callverse in October 2007. Callverse held a New South Wales business name registration for "Face Book".

The panel held that registration of a domain name before a complainant acquires local trade mark rights does not preclude a finding of identity or confusing similarity, as no date-of-acquisition restriction appears in paragraph 4(a)(i) of the auDRP. While registration predating the trade mark may bear on legitimate interest or bad faith, FACEBOOK was inherently distinctive, and the disputed domain name incorporated the mark in its entirety and was confusingly similar to it.

Further, it was highly likely that a significant number of internet users would believe that the disputed domain name led to Facebook's website. Cocktail King, which originally registered the domain name, had no connection with Facebook. Callverse had never offered products or services of its own under the name FACEBOOK, there was no evidence that Callverse was commonly known by that name, and there were no White Pages or Yellow Pages listings for Callverse under it. Because Callverse adduced virtually no evidence supporting its contention that it had established a click-to-call service or made a substantial financial investment in the business, no legitimate interest was established and the registration was held to be in bad faith.

### Domain Names and IP

The DNS was never intended to give rise to proprietary rights in registered names. Because few pre-registration restrictions apply in open gTLDs such as '.com', domain names are allocated on a "first come, first served" basis (whereas eligibility and allocation criteria in Australian '.au' second-level namespaces have historically been stricter).

This creates practical tension because domain names are often valuable commercial assets even though they are not traditional statutory intellectual property rights. Ordinarily, a domain name registration confers a contractual licence governed by the agreement with the registrar.

In April 2001, a US federal court awarded US$65 million to the rightful registrant of 'sex.com' in _Kremen v. Cohen_, after the defendant fraudulently procured a transfer of the domain name using a forged letter to the registrar and operated the site from 1995 onwards. The award reflected estimated profits and damages.

While domain names are generally analysed as contractual licences rather than intellectual property, courts and legislatures have occasionally treated them as intangible property for specific purposes:

* _Hoath v Connect Internet Services_ (2006) 229 ALR 566 – assumed in obiter that a domain name could be treated as a form of property;
* United States _Anticybersquatting Consumer Protection Act 1999_ – treats domain names as a form of intangible property for the purpose of establishing _in rem_ jurisdiction;
* _Network Solutions, Inc. v. Umbro International, Inc._, 259 Va. 759, 770 (2000) – characterised a domain name registration as a contract for services rather than property subject to garnishment;
* _Kremen v. Cohen_ F 3d 1024 – held under California law that a domain name is a form of intangible property capable of supporting a tort action in conversion.

## Trade Marks

Australian trade marks are primarily protected through registration under the _Trade Marks Act 1995_ (Cth). Businesses frequently register domain names (or their distinctive elements) as trade marks to secure statutory protection. Trade marks, generally speaking, are 'signs' (such as names, words, and logos) that traders use to identify the commercial origin of their goods and services and distinguish them from those of other traders. Trade marks are an essential part of branding and can become highly valuable commercial assets (for example, Coca-Cola or Microsoft).

In Australia, trade marks may be registered or unregistered (protected at common law through passing off); registration is not compulsory to protect business reputation, but it confers substantial enforcement advantages. Registered trade marks are generally simpler and less costly to enforce than proving reputation in passing off, and a formal letter of demand citing a registered mark will often resolve clear infringements without litigation.

Trade marks are registered in respect of particular classes of goods and services. Generally, an applicant should seek registration only for goods or services in relation to which the mark is used or intended to be used. If a registered trade mark is not used in good faith in Australia for a continuous three-year period, it becomes vulnerable to removal for non-use under Part 9 (ss 92–105) of the _Trade Marks Act 1995_ (Cth) (see [Australian IP Law: Trade Mark Infringement & Defences](/ausip/trade-mark-infringement/)). Merely configuring a domain name (such as '7now.com.au') as an automatic redirect, or displaying webpage banners that fail to function as a badge of origin for the registered services, does not constitute trade mark use capable of defeating a s 92 non-use removal application (_Seven Network (Operations) Ltd v 7-Eleven Inc_ [2024] FCAFC 65). Thus, the trade mark system cannot be used to lock up a name against all unrelated uses.

Registering a business name, company name, or domain name does not itself confer proprietary rights or an affirmative statutory right to use that name as a trade mark. It is a common misconception that holding a company name, registered business name, or domain name grants exclusive rights to the name or immunises the holder against infringement claims.

Company names and registered business names are administrative registrations and are not designed to confer brand exclusivity. Domain name licences operate similarly, although technical uniqueness prevents two registrants from holding the identical domain string simultaneously. Securing exclusive statutory rights to a commercial name or brand therefore requires registering it as a trade mark (see [Australian IP Law: Trade Mark Registration](/ausip/trade-mark-registration/)).

### Trade Mark Infringement

A trade mark is infringed under s 120(1) of the _Trade Marks Act 1995_ (Cth) by another person's use of a sign if:

* the sign used by the alleged infringer is substantially identical with, or deceptively similar to, the registered trade mark;
* the sign is used in relation to the goods or services in respect of which the trade mark is registered; and
* the sign is used as a trade mark.

For the general elements of trade mark infringement and defences under Australian law, see [Australian IP Law: Trade Mark Infringement & Defences](/ausip/trade-mark-infringement/), and for online intermediary and keyword-advertising issues, see [Intermediary Liability for Trade Mark Infringement](../intermediaries_tm/).

Trade mark enforcement online raises acute territoriality questions. Identical or similar marks may legitimately be owned by unrelated businesses in different jurisdictions without either trader seeking to trade off the other's reputation, creating potential conflict whenever an overseas website is accessible in Australia.

In _Ward Group Pty Ltd v Brodie & Stone plc_ [2005] FCA 471, the Federal Court held that mere passive accessibility of an overseas website in Australia does not constitute trade mark use in Australia; for an overseas website to infringe an Australian trade mark, it must specifically target consumers located in Australia. Conversely, targeting Australian consumers—for example through country selectors, Australian dollar pricing, or shipping options to Australia—does constitute trade mark use in Australia (_International Hair Cosmetics Group Pty Ltd v International Hair Cosmetics Ltd_ [2011] FCA 339). The World Intellectual Property Organisation ("WIPO") has similarly recommended that online use of a sign should be treated as having commercial effect in a jurisdiction only where the website is targeted at that jurisdiction (on cross-border online jurisdiction generally, see [Jurisdiction](/cyberlaw/jurisdiction/)).

Online trade mark claims will also fail where a website is non-commercial (not acting in the course of trade) or supplies only goods and services outside the scope of the Australian registration (subject to s 120(2) and s 120(3)).

## Domain Names and Trade Marks in Australia

**Robert Tranent Explains [Cybersquatting and Applicable Remedies Under the auDRP](https://www.youtube.com/watch?v=YHcpQpF2LVc)**

In Australia, the mere registration of a domain name does not constitute use (and therefore infringement) of a trade mark.[^csr_2003] However, where a domain name is used as a trade mark in connection with advertising or supplying goods or services—as in _Mantra Group Pty Ltd v Tailly Pty Ltd (No 2)_ below—Australian courts have held that it can infringe a registered trade mark under s 120 of the _Trade Marks Act 1995_ (Cth). The Advisory Council on Intellectual Property (ACIP) commented in its 2004 issues paper, _A review of the relationship between trade marks and business names, company names and domain names_:

[^csr_2003]: See _CSR Ltd v Resource Capital Australia Pty Ltd_ [2003] FCA 279.

> "Registered trade mark infringement may occur where a domain name is registered in good faith, where the words in the domain name are identical with, substantially identical with or deceptively similar to a registered trade mark, and where the domain name is connected with a website concerned with trading in the same goods or services, or goods or services of the same description as those in relation to which the trade mark is registered."

To establish trade mark infringement under the _Trade Marks Act 1995_ (Cth), a plaintiff must show that the defendant used the sign as a trade mark—a threshold that bare passive registration of a domain name does not satisfy.

In _CSR Ltd v Resource Capital Australia Pty Ltd_ [2003] FCA 279; (2003) 128 FCR 408, RCA registered 'csrsugar.com' and 'csrsugar.com.au' and offered to sell them to CSR, making no other active trading use of the domains. Hill J observed that:

> “for the purposes of s 120 of the Trade Marks Act 1995 (Cth) … RCA or Mr Boland at no time used or intended to use the domain names as trade marks in relation to either goods or services”

Three further Federal Court decisions illustrate when active deployment of a domain name constitutes use of a sign as a trade mark.

### Buchanan Group Pty Ltd v Sorgetti [2002] FCA 1646

The applicants owned the registered trade mark "BRAND POWER". The respondents registered the domain name 'brandpower.com' and operated a website at that address. Heerey J did not make final findings at the interlocutory stage, but held that it was at least seriously arguable that the respondents had infringed the registered trade mark and granted an interlocutory injunction restraining use of "BRAND POWER" in the course of trade and use of the domain name 'brandpower.com'.

### Sports Warehouse, Inc v Fry Consulting Pty Ltd [2010] FCA 664 (Sports Warehouse)

Sports Warehouse (SW) was a retailer of tennis apparel and gear. Since 1995, it marketed its goods via 'www.tennis-warehouse.com'. In 2005, it filed for an Australian trade mark TENNIS WAREHOUSE in respect of class 35 (online retail services featuring tennis clothes, etc.). The trade mark application was opposed by Fry Consulting, which sold similar products at 'www.tenniswarehouse.com.au'. Fry was successful in opposing the trade mark application as its website had commenced in Australia after SW's.

The appeal turned on whether SW had used the mark TENNIS WAREHOUSE to a sufficient extent to establish that the mark was capable of distinguishing online retailing services at the filing date. The court held that the words were not capable of distinguishing the goods and services, and evidence of use between 1998 and 2002 did not lead to sufficient capability to distinguish.

The court considered _Architects (Australia) Pty Ltd t/a Architects Australia v Witty Consultants Pty Ltd_ [2002] QSC 139, which held that the domain name 'www.architectsaustralia.com.au' was substantially identical to the mark ARCHITECTS AUSTRALIA. Taking that decision into account, Kenny J observed that:

> “in the context of online services, the public is likely to understand a domain name consisting of a trade mark… as a sign for the online services identified by the trade mark as available at the webpage to which it carries the Internet user”

The court concluded that use of the domain name 'www.tennis-warehouse.com' constituted use of the mark TENNIS WAREHOUSE with additions or alterations not substantially affecting its identity.

### Mantra Group Pty Ltd v Tailly Pty Ltd (No 2) ("Mantra")

In _Mantra Group Pty Ltd v Tailly Pty Ltd (No 2)_ [2010] FCA 291; (2010) 183 FCR 450, Mantra was the exclusive on-site letting agent for roughly a third of the apartments in a residential complex called CIRCLE ON CAVILL in Surfers Paradise. Mantra owned three registered trade marks incorporating the words CIRCLE ON CAVILL covering property management and accommodation services.

Tailly was an off-site letting agent for approximately 39 apartments in the CIRCLE ON CAVILL complex. Tailly used the words CIRCLE ON CAVILL across 10 domain names and websites, and embedded CIRCLE ON CAVILL as metatags in its websites' source code, achieving search rankings as high as fourth. Mantra alleged that Tailly had infringed the CIRCLE ON CAVILL trade marks and engaged in misleading and deceptive conduct.

Tailly argued that CIRCLE ON CAVILL merely described the location and name of the apartment complex rather than the commercial origin of Mantra's services, and relied on the defence of good-faith use to indicate geographical origin under s 122(1)(b)(i) of the _Trade Marks Act 1995_ (Cth).

Reeves J rejected both arguments. Although Tailly’s websites contained some descriptive references to CIRCLE ON CAVILL, the court held that “this descriptive use pales into insignificance” beside Tailly's use of the words to denote the commercial origin of its off-site letting services. Further, the phrase “geographical origin… of… services” in the _Trade Marks Act 1995_ (Cth) refers to a country, region, city, or town rather than a privately owned building.

Good faith was also negated because Tailly had repeated CIRCLE ON CAVILL over 250 times in the metatags of each website's source code and throughout its webpages for search-engine optimisation purposes.

Tailly was ordered to transfer the domain names incorporating CIRCLE ON CAVILL to Mantra, restrained by injunction from using CIRCLE ON CAVILL or deceptively similar signs as trade marks, and ordered to account to Mantra for profits derived from bookings made through the infringing websites.

### Summary of Case Law

Mere passive registration of a domain name does not itself constitute use of a sign as a trade mark under s 120 (though depending on the surrounding representations it may still attract liability in passing off or under statutory misleading-conduct rules). A domain name is used as a trade mark where, beyond merely indicating a network address, it functions in the course of trade as a badge of origin distinguishing goods or services from those of other traders. Under the _Trade Marks Act 1995_ (Cth), a trader may not use another's registered trade mark in a domain name connected to a website advertising or supplying goods or services covered by the registration.

Where a trader embeds another's registered trade marks excessively in website metatags, it will have difficulty establishing good-faith descriptive use under s 122(1)(b). Courts may grant injunctions restraining infringing use of domain names, metatags, and search-engine keywords containing registered trade marks, compel transfer of the domain names, and award damages or an account of profits together with costs.

Standard technical elements such as 'www.', '.com', or hyphens within a domain name do not substantially affect the identity of the trade mark incorporated in that domain name.

## Australian Consumer Law contraventions and Passing Off

In several decisions, the use of domain names, online storefronts, or website metatags has been held to constitute passing off or contravene the statutory prohibitions on misleading or deceptive conduct and false representations (formerly ss 52 and 53 of the _Trade Practices Act 1974_ (Cth) ("TPA"), now ss 18 and 29 of the Australian Consumer Law in Schedule 2 to the _Competition and Consumer Act 2010_ (Cth)). Courts have made orders requiring respondents to transfer, cancel, or de-register disputed domain names or display corrective disclaimers. For the Australian law of passing off and s 18 of the Australian Consumer Law—and for keyword advertising—see [Australian IP Law: Passing Off](/ausip/passing-off/) and [Intermediary Liability for Trade Mark Infringement](../intermediaries_tm/).

* _Mark Foys Pty Ltd v TVSN (Pacific) Ltd_ [2000] FCA 1626 – use of 'markfoys.com.au' in online retail trading.

* _Sydney Markets Ltd v Sydney Flower Market Pty Ltd_ [2002] FCA 124 – competing domain names 'sydneyflowermarket.com.au' (respondent) and 'sydneyflowermarket.com', 'sydneyflowermarket.net', and 'sydneyflowermarket.net.au' (applicant).

* _The Architects (Australia) Pty Ltd v Witty Consultants Pty Ltd_ [2002] QSC 139 – respondent registered and extensively advertised 'architectsaustralia.com.au'; applicant succeeded in misleading and deceptive conduct.

* _CSR Ltd v Resource Capital Australia Pty Ltd_ [2003] FCA 279 – cybersquatter registration of 'csrsugar.com' and 'csrsugar.com.au' amounted to misleading and deceptive conduct under the TPA.

* _Kailash Center for Personal Development Inc v Yoga Magik Pty Ltd_ [2003] FCA 536 – unauthorised use of “mumford” in yoga website metatags.

* _Macquarie Bank Ltd v Seagle_ [2008] FCA 1417 – registrant contravened TPA s 52 by registering and operating domain names incorporating 'Macquarie Bank' across '.com', '.net', and '.us' namespaces.

* _Hashtag Burgers Pty Ltd v In-N-Out Burgers, Inc_ [2020] FCAFC 235 – affirmed that operating and promoting an Australian burger business under 'DOWN-N-OUT' infringed 'IN-N-OUT' under s 120(1) of the _Trade Marks Act 1995_ (Cth) and constituted passing off and misleading or deceptive conduct under the Australian Consumer Law, holding the company directors personally liable as joint tortfeasors for knowing involvement.

* _The Pokémon Company International, Inc v Pokemon Pty Ltd_ [2022] FCA 1561 – urgent interlocutory injunctions granted under the Australian Consumer Law restraining unauthorised website and blockchain/NFT promotions ('PokeWorld') falsely claiming official affiliation with Pokémon characters and marks.

* _Jacksons Drawing Supplies Pty Ltd v Jackson's Art Supplies Ltd_ [2025] FCA 530; _(No 2)_ [2025] FCA 1127 – localising an overseas e-commerce storefront for Australian consumers (using Australian dollar pricing, an Australian URL subdirectory, and a local dispatch warehouse) created a misleading representation and passing off against an established local retailer; relief in _(No 2)_ tailored prominent disclaimers rather than an outright prohibition given delay.
