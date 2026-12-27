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

## Domain Names

DNS stands for Domain Name System ('DNS'). The DNS translates a domain name, which is the text you type into a web browser to access a website, such as facebook.com, google.com, or qut.edu.au, into its corresponding IP address. This IP address is a unique series of numbers assigned to each device on the Internet. For example, one of facebook.com's IPv4 addresses is '173.252.120.6'. There are two versions of IP addresses in use: IPv4 and IPv6. IPv4 addresses, like the one mentioned above, consist of four groups of numbers separated by periods. However, the central IANA IPv4 address pool (and APNIC's regional pool) reached exhaustion in 2011, driving the transition to IPv6, which uses a longer address format such as '2401:db00:21:7007::1000'. Since domain names are relatively simple and consist of easy-to-remember words, the Domain Name System plays a crucial role in making the internet more accessible to users by converting these user-friendly domain names into the numerical IP addresses that computers use to identify each other on the network.

### The Domain Name Structure

Domain names, like _qut.edu.au_, have three main levels:
  * Top level domain (TLD) - e.g. '.au'
  * Second level domain (2LD) - e.g. '.edu'
  * Third level domain (3LD) - e.g. 'qut'

### Types of Domain Names

At the top of the DNS hierarchy is the root zone file, administered by the Internet Assigned Numbers Authority (IANA), having transitioned from US Department of Commerce (NTIA) oversight to the global multistakeholder community via ICANN and Public Technical Identifiers (PTI) on 1 October 2016. The root zone file contains a list of the names and numeric IP addresses of the authoritative DNS root name servers for all the top level domains published to the internet by 13 root name servers at more than 80 locations in 34 countries, maintained by a variety of organisations. Root name servers contain information about the name servers of all the top level domains (TLDs) and country code top level domains (ccTLDs), redirecting internet traffic to the name server for the relevant TLD or ccTLD as indicated in the domain name. Verisign Global Registry Services maintains the primary root server, called “a.root-servers.net” and copies of its central database, the root zone file, are stored on each of the 12 additional root servers.

The root name servers are computers that maintain the authoritative list of top level domain names and which contain pointers to other computers containing directories of domains at the second, third and subsequent levels of the hierarchy. The root name servers answer queries from other parts of the DNS but no internet traffic passes through them.  If a name server receives a query for which it does not have any information, it forwards the query to a root name server which then answers with a referral to the authoritative servers for the appropriate TLD or with an indication that no such TLD exists.  

TLDs can be either generic (gTLD) or country codes (ccTLD). Generally, ccTLDs can only be used by companies that are established in that location or individuals located there. Examples of gTLDs are '.edu', '.com', '.org' and '.net'. ccTLDs include '.au', '.uk' and '.de'.

TLDs can be open, restricted or sponsored. Open TLDS (e.g. '.com' and '.net') can be used by anybody. In contrast, to register a restricted domain name (e.g. '.edu' and '.gov'), eligibility criteria must be met. Finally, sponsored domain names (e.g. '.museum', '.jobs') are only available to particular stakeholders. An organition who sponsors the domain name is able to set rules about how these domains may be used.

### Registering A Domain Name In The .au ccTLD

*(Darren Brown's overview video on Domain Name Registration in Australia is unavailable.)*

All `.au` domain name licences are governed by the _.au Domain Administration Rules: Licensing_ (Policy No. 2019-01), which commenced on 12 April 2021 (replacing the former 2008-06 rules) and was updated on 24 March 2022 to introduce the `.au direct` namespace.[^auda_2019_01] A `.au` domain name licence may only be allocated to a person who satisfies the **Australian Presence** requirement (para 1.4, covering Australian citizens and permanent residents, Australian-registered companies and registrable bodies, registered business names, partnerships, trusts, incorporated associations, Australian trade mark owners or applicants, and related entities). Each domain name must satisfy syntactical requirements (including consisting of 2 to 63 characters using letters `a–z`, numbers `0–9`, or hyphens, starting and ending with a letter or number, and avoiding hyphens in the third and fourth positions unless an internationalised domain name).

**`.au direct` Namespace (Second-Level `.au`)**

Since 24 March 2022 (with general availability opening in October 2022 after a priority allocation window for existing `.au` licensees), registrants may register domain names directly at the second level (such as `example.au`) under para 2.4.3.[^auda_direct] Any person satisfying the Australian Presence requirement may apply for a `.au direct` licence without commercial-entity status or name-match allocation restrictions.

**`.com.au` and `.net.au` Allocation Rules**

Under para 2.4.4, a person applying for a `.com.au` or `.net.au` licence must be a **Commercial Entity**, and the domain name applied for must be:

* a **Match** or **Acronym** of the person's company, business, statutory, or personal name (or of a related Australian body corporate, partnership, or trust);
* a **Match** of the person's Australian registered or pending trade mark; or
* a **Match** or **Synonym** of the name of a service the person provides, goods the person sells, an event the person registers or sponsors, an activity the person facilitates, teaches, or trains, or premises the person operates.

These objective Match, Acronym, and Synonym criteria replaced the former 'close and substantial connection' test. Where an applicant establishes Australian Presence solely by relying on an Australian trade mark, para 2.4.5 requires the domain name to be an **Exact Match** to the words that are the subject matter of that trade mark.

[^auda_2019_01]: auDA, [_.au Domain Administration Rules: Licensing_ (Policy No. 2019-01)](https://www.auda.org.au/au-domain-names/au-rules-and-policies/au-domain-administration-rules-licensing-2/).
[^auda_direct]: auDA, [_.au Direct Priority Allocation Process_](https://www.auda.org.au/au-domain-names/the-different-au-domain-names/au-direct-domain-names/au-direct-priority-allocation-process/).

### Care and Control

The Domain Name System comes under the coordination of the Internet Corporation for Assigned Names and Numbers, [ICANN](https://en.wikipedia.org/wiki/ICANN), a non-profit corporation based in California. ICANN coordinates global DNS identifiers and is a '[choke point](https://web.archive.org/web/20260306083546/https://techland.time.com/2010/12/03/wikileaks-domain-name-killed-and-why-it-wont-kill-wikileaks/)' for regulation. The .au Domain Administration (auDA) administers the `.au` ccTLD. auDA contracts [Identity Digital Australia](https://www.auda.org.au/registrar-resources/the-au-registry/) to operate the `.au` registry, and accredits [31 registrars](https://www.auda.org.au/registrar-resources/list-of-au-accredited-registrars/) to offer registration services.

### Registering and Transferring Domain Names

Domain names are registered on a first-come, first-served basis. There is no general prohibition on registering domain names if a similar trade mark exists and trade marks owners have no general right to own corresponding domain names. Further, there is no obligation on the Registrar to consider whether the requested domain name infringes the rights of any third party. These factors mean that anybody eligible can apply to register an available domain name by entering a contract with an accredited registrar.

Under Policy No. 2019-01, a `.au` domain name licence may be registered or renewed for a licence period of **1, 2, 3, 4 or 5 years** (para 1.4), with ongoing renewal provided the registrant remains eligible. Once a licence expires, the registrant has a **30-calendar-day** renewal grace period before the domain name becomes available to the public on a first-come, first-served basis (paras 2.14.4–2.14.5). There are no limits on the number of domain names that an eligible person can register.

The former six-month transfer lock has been abolished: under paras 2.13.1–2.13.3 of Policy No. 2019-01, a registrant may transfer an unexpired licence through a registrar at any time, provided both parties satisfy applicable eligibility and allocation criteria and the licence is not subject to an active complaint, dispute resolution proceeding, or court proceeding.

## Domain Name Disputes

There is an apparent need for more straightforward, inexpensive procedures for resolving disputes between domain name Registrants and third parties about entitlement to register and use domain names. A WIPO report in 1999 entitled _The Management of Internet Names and Addresses: Intellectual Property Issues_  recommended the introduction of mandatory and uniform procedures for resolving disputes about names registered in the gTLDs. Acceptance of this recommendation led to development of the Uniform Domain Name Dispute Resolution Policy (UDRP). This policy was approved by ICANN in October 1999 and entered into force on 1 January 2000.

Following its introduction in 2000, the UDRP rapidly became the international standard for resolving domain name disputes. The UDRP establishes procedures for dealing with disputes between a domain name Registrant and a third party complainant (ie, a party other than the Registrar) in cases where the DN is identical or confusingly similar to the complainant’s trade mark and it is alleged that the domain name has been registered and is being used in bad faith.

The UDRP applies to disputes across [all ICANN-accredited gTLDs](https://www.wipo.int/amc/en/domains/gtld/), including legacy domains (`.com`, `.org`, `.net`, `.biz`, `.info`, `.name`) as well as over 1,200 new gTLDs delegated since 2012, through inclusion of the UDRP in ICANN Registrar Agreements. The UDRP is designed to protect existing trade marks by discouraging, and resolving disputes about the abusive registration of trade marks as domain names. Where a domain name has been registered and used in bad faith, it can be cancelled or transferred to the trade mark owner.

The UDRP acknowledges that other avenues are available for resolution of trade mark-based domain name disputes between a Registrant and third party complainant. For example, disputes can be resolved by mutual agreement between the parties, arbitration, or proceedings in a court of competent jurisdiction.

### Types of Disputes

Disputes over who should have the rights to use a domain name can arise in many different ways, including:

* __Competing Claims__: between trade mark owners with competing claims. So, for example, we might imagine a dispute between Apple Corps (the Beatles' record company) and Apple Computer.

* __Cybersquatting__: involves the bad faith, abusive registration and use of the distinctive trade marks of others as domain names, with the intention to profit from the goodwill associated with those trade marks, typically by offering the domain name for sale at a substantial profit (e.g. qant.as (registered in Western Samoa) and westp.ac (Ascension Islands)).

* __Typosquatting__: involves the registration of a deliberate misspelling of a popular domain name in order to divert trade or traffic – micrsoft.com

* __Criticism Sites__: domain name is registered with the aim of criticising or defaming another person or company

* __Reverse Domain Name Hijacking__: involves a complaint brought in bad faith by a third party against a domain name Registrant, in an attempt to deprive the Registrant of the domain name it has registered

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

Clause 4(c) provides the definition of a legitimate interest:
  * Bona fide offering of goods or services under the name;
  * The registrant has been commonly known by the domain name; or
  * A legitimate, non-commercial or fair use of the domain name, without intent for commercial gain to misleadingly divert consumers or to tarnish the trade mark or service mark at issue.

#### Bad Faith

**Watch an [overview of the UDRP and the meaning of 'bad faith'](https://youtu.be/WFdUt9urNhs) by Josephine Hungerford**

Neither the UDRP nor the auDRP provides an exhaustive definition of 'bad faith', but both enumerate circumstances amounting to bad faith in paragraph 4(b):
  * Domain name registered primarily for the purpose of selling, renting or otherwise transferring the domain name registration to the owner of the name, trade mark or service mark (or a competitor) for valuable consideration in excess of documented out-of-pocket costs;
  * Domain name registered in order to prevent the owner of the name, trade mark or service mark from reflecting it in a corresponding domain name;
  * Domain name registered primarily for the purpose of disrupting the business or activities of another person;
  * By using the domain name, the registrant has intentionally attempted to attract, for commercial gain, internet users to the website by creating a likelihood of confusion with the complainant's name or mark; or
  * Under **auDRP Schedule A para 4(b)(v)** specifically, any of the registrant's representations or warranties as to eligibility or third-party rights given on application or renewal are, or subsequently become, false or misleading in any manner.

Where the second registrant can establish a right and legitimate interest in the domain name under paragraph 4(c) of the UDRP (or auDRP), it is likely that the domain name has not been registered in bad faith. Circumstances which indicate that the domain name has not been registered in bad faith include the honest use of the domain name in connection with an offering of goods or services, the registrant of the second domain name being commonly known by the domain name or the legitimate and non-commercial use of the domain name without the intent to divert the consumer or tarnish the name or trademark in question.

### Domain Name Disputes in Australia

Administrative dispute resolution procedures based on the UDRP have been adopted by the administrators of many ccTLDs, including the `.au` ccTLD. The .au Domain Administration (auDA) board[^audrp_proceedings] approved the _Dispute Resolution Working Party Report_ (June 2001) recommendations for a dispute resolution policy. It adopted the auDRP, which is based on the UDRP, and applies to all `.au` namespaces (now governed by Policy No. 2016-01).[^audrp_policy] The auDRP commenced on 1 August 2002 and provides a cheaper, faster alternative to litigation for resolving disputes between a registrant and another party claiming rights to the domain name. Complaints are submitted to an [auDA-approved dispute resolution provider](https://www.auda.org.au/au-domain-names/complaints-and-disputes/au-disputes/the-audrp-process/) and are heard by a panel of either 1 or 3 panellists. The approved auDRP providers are:

* **Resolution Institute**
* **World Intellectual Property Organisation (WIPO)**

[^audrp_proceedings]: auDA, [auDRP Proceedings Database](https://www.auda.org.au/au-domain-names/complaints-and-disputes/au-disputes/audrp-proceedings-database/).
[^audrp_policy]: auDA, [_.au Dispute Resolution Policy (auDRP)_ (Policy No. 2016-01)](https://www.auda.org.au/au-domain-names/au-rules-and-policies/au-dispute-resolution-policy-audrp-2016-01).

### Domain Name Disputes in the United States

In the United States, the inadequacies of the existing laws in dealing with cybersquatting led Congress to enact the _Anticybersquatting Consumer Protection Act 1999_ ("ACPA") which amended the _US Trademark Act 1946_ (the Lanham Act)
ACPA creates civil liability for registration, trafficking in or use of a domain name that is identical or confusingly similar to a distinctive trade mark or which dilutes a famous trade mark. It applies to personal names as well as distinctive trade marks and famous trade marks where the registration, trafficking in or use of the domain name is done with a bad faith intent to profit from the mark

The ACPA sets out a non-exhaustive list of factors to be applied in determining, on a case-by-case basis, whether a domain name holder is acting in bad faith. Remedies under the ACPA include injunctions, forfeiture, cancellation or transfer of the domain name, recovery of profits and actual damages or, at the election of the trade mark owner, statutory damages of $1,000 to $100,000 per domain name.

### Examples of Domain Name Disputes

**The "sucks" cases - Wal-Mart Stores, Inc. v. wallmartcanadasucks.com and Kenneth J. Harvey (Case No. D2000-1104)**

A domain name was registered as 'wallmartcanadasucks.com'. It was held that this was free speech, and there was public interest in parodic expression. Therefore, no cyber-squatting occurred. C/f the earlier case of Wal-Mart Stores, Inc. v. Walmartsucks and Walmarket Puerto Rico (Case No. D2000- 0477).

**Celebrity Names**

In the case involving the domain name 'brucespringsteen.com', the panel stated that “the Internet is an instrument for purveying information, comment and opinion… and any attempt to curtail its use should be strongly discouraged” & thus, there is no cybersquatting c/f older cases such as 'celinedion.com' and 'juliaroberts.com'. The law remains unclear in this area.

**Facebook Inc. v. Callverse Pty Ltd (Case No. DAU2008-0007)**

The complainant was Facebook Inc and the respondent Callverse Pty ltd (from Australia). The disputed domain name 'facebook.com.au' was registered by the respondent with NetRegistry Pty Ltd. Facebook owned numerous trade marks for the FACEBOOK word that were registered in many countries worldwide. It had five registered trade marks for the FACEBOOK word in Australia, two of which were registered prior to commencement of the proceedings. The disputed domain name was first registered by Cocktail King Australia Pty Ltd in 2005 and was transferred to Callverse in October 2007. Callverse was the proprietor of a business in New South Wales called "Face Book".

It was held that registration of a domain name before a complainant acquires trade mark rights in a name does not prevent a finding of identity or confusing similarity, as no specific reference to the date of acquisition is made in the AuDRP. If registration of the disputed domain name predates the acquisition of the trade mark, that fact may be relevant to the assessment of whether or not a respondent has rights or a legitimate interest in the domain name or whether the registration was in bad faith. The trade mark, however, was inherently distinctive, and therefore the disputed domain name incorporated a distinctive mark in its entirety and was thus confusingly similar to the trade mark.

Further, it was held to be highly likely that a significant number of internet users would beleive that the disputed domain name would lead to Facebook's website. Cocktail King, who originally registered the domain name, had no connection with Facebook. Callverse never offered any products or services of its own under the name FACEBOOK, there is no evidence that Callverse is commonly known by the name FACEBOOK and there are no White Pages or Yellow Pages listings for Callverse under this name. Since Callverse provided essentially no evidence for its contention that it had established a click to call service or had made considerable financial investment in business, there was no legitimate interest. The registration was in bad faith.

### Domain Names and IP

The DNS was never intended to give rise to any proprietary rights in the names which were registered under the system. As there are few limitations on who can register a domain name, particularly at the .com level, domain names are allocated on a "first come, first served" basis. (In Australia, eligibility and allocation criteria for .au 2LDs have always been more strict than for the gTLDs).

This causes potential problems, since domain names are an important asset of any business with an internet presence. They may not be intellectual property, but they can be very valuable. A domain name is a contractual right, held under licence from the Registrar.

In April 2001, a US Federal Court awarded $US65 million to the owners of the domain name sex.com: _Kremen v Cohen_. The defendant fraudulently obtained the domain name by means of a forged letter to the domain name Registrar and had illegally operated the site from 1995 onwards. The award comprised an estimate of the illegal profits earned by the defendant as well as damages incurred by the owners.

Domain names are generally not treated as IP but there are exceptions:

* _Hoath v Connect Internet Services_ (2006) 229 ALR 566 (see p 369 – course book) – obiter – assumed that domain name was a form of property
* US – _the Anticybersquatting Consumer Protection Act 1999_ – domain names treated as a form of intangible property in order to establish in rem jurisdiction
* _Network Solutions Inc v Umbro International Inc_ 259 Va 759 at 770 domain name was a contract for services rather than property
* _Kremen v Cohen_ F 3d 1024 – action for conversion where the underlying property was a domain name – Court held that domain names are a form of intangible property that can support a claim of conversion

## Trade Marks

Australian trade marks are usually protected through registration under the Commonwealth _Trade Marks Act_ 1995 (Cth). It has become increasingly common for businesses to register domain names as trademarks, in order to gain more protection for them. Trade marks ("TM"), generally speaking, are those ''signs'' (traditionally, names, words and logos) that businesses use to identify themselves and the goods and services they provide. Because of the vital commercial role that trade marks play, no business enterprise can function without TMs. A TM is a sign used in trade or commerce to indicate source of goods or services, and distinguish them from those of other traders. TMs are extremely important for businesses as they are an essential part of branding of goods and services. TMs can be a very valuable commercial asset (e.g. Coca Cola, Microsoft).

In Australia, TMs can be either registered or unregistered (common law); registration is not compulsory for protection of business reputation. However, registration confers considerable advantages, so should be done where possible. In particular, registered trade marks are easier and cheaper to enforce. Obtaining a trade mark registration under the _Trade Marks Act 1995_ (Cth) may be seen as taking out a form of insurance. If registered owners of trade marks consider that their TMs have been infringed, they have a comparatively cheap and expeditious way of taking action against the infringer. In many cases, a letter of demand to the infringer providing details of the owner's registration will enable the matter to be settled out of court.

TMs are registered in respect to particular classes of goods and services. Generally, a TM can only be registered in relation to the particular types of goods or services it is used in relation to. If a TM is not used in good faith for a continuous three-year period, it is vulnerable to removal for non-use under Part 9 (ss 92–105) of the _Trade Marks Act 1995_ (Cth) (see [Australian IP Law: Trade Mark Infringement & Defences](/ausip/trade-mark-infringement/)). Thus, the TM system cannot be used to secure rights in a name against all other uses of that name.

The registration of business, company, or domain names does not confer property rights or rights to use the name as a TM. It is a common misconception that a company name or registered business or domain name gives exclusive rights to the name, and that it is not possible for anyone else to adopt a similar name.

Company names and registered business names are often permitted to co-exist. This is because, unlike the registered TM system, the systems of registering company and business names are not intended to give exclusivity over names. The position in relation to domain names is similar, though the registration procedure will provide additional security. It follows that the best way of securing exclusive rights to a company or business name or domain name is through registration of the name as a trade mark.

### Trade Mark Infringement

A trade mark is infringed under s 120(1) of the _Trade Marks Act 1995_ (Cth) by another person's use of the name if:
  * The sign used by the potential infringer is substantially identical with or deceptively similar to the trade mark;
  * The sign is used in relation to the goods or services in respect of which the trade mark is registered; and
  * The sign is used as a trade mark.

For the general elements of trade mark infringement and defences under Australian law, see [Australian IP Law: Trade Mark Infringement & Defences](/ausip/trade-mark-infringement/), and for online intermediary and keyword-advertising issues, see [Intermediary Liability for Trade Mark Infringement](../intermediaries_tm/).

Trade mark infringement is problematic online, especially due to territorial problems. There is potential that the same trade mark can be owned by different companies in different jurisdictions - with no intention of either owner trading off each other's reputation. This means that the rights of a trade mark owner in one jurisdiction may be infringed by an overseas website being accessible within the jurisdiction.

In _Ward Group Pty Ltd v Brodie & Stone Plc_ [2005] FCA 471, the Federal Court held that for an overseas website to constitute trade mark infringement in Australia, the website must specifically target users located in Australia. The World Intellectual Property Organisation ("WIPO") similarly recommended that a trade mark cannot be seen to have commercial effect in a particular jurisdiction unless the website that uses that trade mark is targeted at that place.

Issues also arise in online trade mark infringement cases, as some websites may not be engaging in trade or commerce at all, or may be selling goods and services different to those claimed within the registration. If this occurs, trade mark infringement proceedings will not be successful.

## Domain Names and Trade Marks in Australia

**Robert Tranent Explains [Cybersquatting and Applicable Remedies Under the auDRP](https://www.youtube.com/watch?v=YHcpQpF2LVc)**

In Australia, the mere registration of a domain name does not constitute use (and therefore infringement) of a trade mark.[^csr_2003] However, where a domain name is used as a trade mark in connection with advertising or supplying goods or services—as in _Mantra Group Pty Ltd v Tailly Pty Ltd (No 2)_ below—Australian courts have held that it can infringe a registered trade mark under s 120 of the _Trade Marks Act 1995_ (Cth). The Advisory Council on Intellectual Property (ACIP) commented in its 2004 issues paper, _A review of the relationship between trade marks and business names, company names and domain names_:

[^csr_2003]: see _CSR Ltd v Resource Capital Australia Pty Ltd_ [2003] FCA 279.

>"Registered trade mark infringement may occur where a domain name is registered in good faith, where the words in the domain name are identical with, substantially identical with or deceptively similar to a registered trade mark, and where the domain name is connected with a website concerned with trading in the same goods or services, or goods or services of the same description as those in relation to which the trade mark is registered."

To establish trade mark infringement, the Trade Marks Act requires that a defendant has used a mark as a trade mark – this is difficult to establish in relation to the mere registration of a domain name.

In _CSR Limited v Resource Capital Australia Pty Ltd_ (2003) 128 FCR 408 RCA, a cybersquatter, registered csrsugar.com and csrsugar.com.au and offered to sell them to CSR. RCA did nothing with the domain names except to offer this sale. Hill J observed that:

>“for the purposes of s 120 of the Trade Marks Act 1995 (Cth) … RCA or Mr Boland at no time used or intended to use the domain names as trade marks in relation to either goods or services”

Three Federal Court decisions shed some light on when use of a domain name constitutes use of that name as a trade mark.

### Buchanan Group Pty Ltd v Sorgetti [2002] FCA 1646

The applicants owned the registered TM "BRAND POWER". The respondents obtained the domain name 'brandpower.com' and developed a website at that address. Heery J did not reach a conclusion, but expressed the view that it was at least arguable that the respondents have infringed the applicant's TM and issued an interlocutory injunction restraining the use of the words "BRAND POWER" in the course of trade and the domain name 'brandpower.com'.

### Sports Warehouse, Inc v Fry Consulting Pty Ltd [2010] FCA 664 (Sports Warehouse)

Sports Warehouse (SW) was a retailer of tennis apparel and gear. Since 1995, it marketed its goods via 'www.tennis-warehouse.com'. In 2005, it filed for an Australian trade mark TENNIS WAREHOUSE in respect of class 35 (online retail services featuring tennis clothes etc.).  The trade mark application was opposed by Fry Consulting, who were selling similar products at 'www.tenniswarehouse.com.au'. Fry was successful in opposing the trade mark application as its website had commenced in Australia after SW's.

The appeal turned on whether SW had used the mark TENNIS WAREHOUSE to a sufficient extent to establish that the mark was capable of distinguishing online retailing services at the filing date. The court held that the words were not capable of distinguishing the goods and services, and evidence of use between 1998 and 2002 didn't lead to sufficient capability to distinguish.

The court relied on the decision in Architects (Aust) Pty Ltd t/a Architects Australia v Witty Consultants Pty Ltd [2002] QSC 139 which held that the domain name 'www.architectsaustralia.com.au' was substantially identical to the mark ARCHITECTS AUSTRALIA. Taking this decision into account, Kenny J observed that
>“in the context of online services, the public is likely to understand a domain name consisting of a trade mark… as a sign for the online services identified by the trade mark as available at the webpage to which it carries the Internet user”

The court concluded that the use of the domain name 'www.tennis-warehouse.com' constituted use of the mark TENNIS WAREHOUSE with additions or alterations that did not substantially affect the identity of the mark.

### Mantra Group Pty Ltd v Tailly Pty Ltd (No 2) ("Mantra")

Mantra was the exclusive on-site letting agent of about a third of the apartments in a residential apartment complex called, CIRCLE ON CAVILL, located at Surfers Paradise. Mantra owned three registered TMs incorporating the words, CIRCLE ON CAVILL, covering various property management and accommodation services.

Tailly was the off-site letting agent for approximately 39 apartments in the CIRCLE ON CAVILL complex. Tailly used the words CIRCLE ON CAVILL in 10 domain names and websites. Tailly also used the words CIRCLE ON CAVILL as metatags in its websites' source code. Tailly achieved rankings for its websites as high as number 4. Mantra alleged that Tailly had infringed the CIRCLE ON CAVILL trade marks and had engaged in misleading and deceptive conduct.

Tailly argued that CIRCLE ON CAVILL described the location and the name of the apartment complex, not the origin on Mantra's goods and services. Further, it argued that the words CIRCLE ON CAVILL were used in good faith to indicate the geographical origin of its accommodation (a defence to infringement (sub-section 122 (1)(b)(i) Trade Marks Act)).

Reeves J rejected both of Tailly's arguments.  Although Tailly’s websites did contain descriptive uses of the words CIRCLE ON CAVILL, the court held "this descriptive use pales into insignificance” when compared to the use Tailly made of those words to denote Tailly as the origin of the off-site letting services. The phrase "geographic origin… of… services" in the TMA refers to the name of a country, region, city, town, and not to a privately-owned building.

Good faith was not made out because the words CIRCLE ON CAVILL had been used over 250 times as metatags in the source code for each website, and the words were used repeatedly on the websites for search engine optimisation purposes.

Tailly was ordered to transfer to Mantra registration of the domain names incorporating the CIRCLE ON CAVILL words. Further, an injunction was ordered restraining Tailly from using CIRCLE ON CAVILL or similar words as trade marks. Finally, Tailly was ordered to pay Mantra its profits derived from bookings sourced via the infringing websites.

### Summary of Case Law

The mere registration of a domain name does not constitute use of a sign as a trade mark (but may still constitute passing off at common law or misleading or deceptive conduct). A domain name may be used as a trade mark when it can be shown to be a sign used in trade to distinguish goods and/or services from those of other traders in addition to operating to indicate the location of a website. Under the Trade Marks Act it is not permissible to use another's registered trade mark as part of a domain name if the domain name links to a website which uses the registered mark to advertise or market goods or services in respect of which the trade mark is registered.

Including another's trade marks excessively in metatags on a website – you may have difficulty relying on good faith defence under the Trade Marks Act. Court can order injunction to restrain the use of domain names, metatags and search engine keywords that contain registered trade marks and the transfer of the domain name, an award of legal costs and damages or an account of profits.

"www.", ".com" or hyphens within a domain name do not substantially affect the identity of the trade mark contained in the domain name.

## Australian Consumer Law contraventions and Passing Off

In several decisions, the use of domain names or website metatags has been held to contravene passing off or the statutory prohibition on misleading or deceptive conduct and false representations (formerly ss 52 and 53 of the _Trade Practices Act 1974_ (Cth), now ss 18 and 29 of the Australian Consumer Law in Schedule 2 to the _Competition and Consumer Act 2010_ (Cth)). In these cases, courts have made orders requiring all necessary steps to be taken to transfer, cancel or de-register the disputed domain name. For the Australian law of passing off and s 18 of the Australian Consumer Law—and for keyword advertising—see [Australian IP Law: Passing Off](/ausip/passing-off/) and [Intermediary Liability for Trade Mark Infringement](../intermediaries_tm/).

* _Macquarie Bank Ltd v Seagle_ [2008] FCA 1417 – registrant breached TPA s 52 in registering domain names related to Macquarie Bank  in .com, .net and .us domains

* _The Architects (Australia) Pty Ltd v Witty Consultants_ [2002] QSC 139 – Witty registered the website 'architectsaustralia.com.au' and extensively advertised it. AA succeeded in action for misleading and deceptive conduct.

* _CSR Ltd v Resource Capital Australia Pty Ltd_ [2003] FCA 279 – RCA (cybersquatter) registered 'csrsugar.com' and 'csrsugar.com.au', amounting to misleading and decptive conduct

* _Kailash Center for Personal Development Inc v Yoga Magik Pty Ltd_ [2003] FCA 536 - the use of “mumford” in yoga web site metatags.

* _Mark Foys Pty Ltd v TVSN (Pacific) Ltd_ [2000] FCA 1626 - Markfoys.com.au

* _Sydney Markets Limited v Sydney Flower Market Pty Ltd_ [2002] FCA 124 - sydneyflowermarket.com.au (respondent), sydneyflowermarket.com, sydneyflowermarket.net and sydneyflowermarket.net.au (applicant)

Prior to 1999, there was no specific dispute resolution mechanism for disputes involving TLDs (2002 for .au 2LDs). Instead, dispute resolution required court action for infringement of a registered trade mark, contravention of the TPA or passing off.
