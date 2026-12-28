---
layout: default
title: Artificial Intelligence
nav_order: 105
parent: Governing the Internet
---


# Artificial Intelligence
{: .no_toc }

1. Table of Contents
{:toc}

This chapter explores the interaction between artificial intelligence (AI) and the internet, with a focus on the current growth in AI, the regulation of AI and associated challenges, and how AI can be used as a regulatory tool.


Artificial intelligence is a type of technology that simulates human behaviour and creativity to perform tasks, mimicking aspects of human intelligence. Most systems described as artificial intelligence today are built on machine learning. Deep learning is a subset of machine learning, and generative AI is an application built on top of both:

| Term | What it does | Example |
|------|--------------|---------|
| Machine learning | The broad technique: a system improves the accuracy of its decisions by analysing large datasets, often relying on human input to label or correct the data. | Facial recognition in smartphone technology |
| Deep learning | A subset of machine learning that uses layered neural networks to analyse data and draw inferences without human input at each step. | Chatbots and virtual assistants |
| Generative AI | An application built on machine learning and deep learning: it analyses patterns in existing data in order to create new material. | ChatGPT and Microsoft Copilot |

Generative AI has changed how people find information, producing answers to complex questions in seconds. These systems are trained on large datasets drawn substantially from the open internet. They rarely identify the sources underlying a given response, and where they do attribute, the attribution is not always correct. That creates a problem for the people whose work forms the training data: their material may be used without attribution, compensation, or any means of objecting. Whether Australia's existing legal framework adequately addresses this is the subject of active policy debate, discussed at [Authors' rights and remedies](#authors-rights-and-remedies) below.

## Regulation

Due to its rapid growth and development, regulatory mechanisms have struggled to keep up. However, the implementation of AI regulations has seen a sharp rise in recent years.[^5]

### Australia

Australian lawmakers have started to regulate the use of AI. The [_Online Safety (Basic Online Safety Expectations) Determination 2022_ (Cth)](/cyberlaw/content/#basic-online-safety-expectations),[^6] made under section 45 of the _Online Safety Act 2021_ (Cth),[^7] seeks to protect internet users and reduce the risk of misuse of AI-generated content online, including deepfakes. The Determination requires regulated service providers to take reasonable steps to ensure that safety is embedded throughout the design, implementation, and maintenance of AI features delivered to users. Reasonable steps include undertaking safety assessments, providing educational tools for users, monitoring the data used as training material for AI systems, and implementing mechanisms to detect harmful content. The Determination also requires providers to take proactive steps to reduce the risk of their AI systems being used to generate harmful content.[^8]

Other Australian federal and state legislation—such as the [_Privacy Act 1988_ (Cth)](/cyberlaw/privacy/),[^9] the _Privacy and Personal Information Protection Act 1998_ (NSW),[^10] and the _Privacy Legislation Amendment (Enforcement and Other Measures) Act 2022_ (Cth)[^11]—regulates aspects of AI data handling online, although Australia has not enacted dedicated standalone AI legislation. The Australian Government has conducted a series of consultations and governance initiatives on the safe and responsible use of AI:

- **June 2023**: Released a discussion paper on the safe and responsible use of AI for public comment, examining opportunities, risks, and potential regulatory responses.[^12]
- **September 2023**: Established the [AI in Government Taskforce](https://www.dta.gov.au/blogs/ai-government-taskforce-examining-use-and-governance-ai-aps).
- **January 2024**: Published its interim response acknowledging high-risk AI challenges and outlining potential mandatory guardrails.[^13]
- **February 2024**: Appointed the [Artificial Intelligence Expert Group](https://www.industry.gov.au/science-technology-and-innovation/technology/artificial-intelligence#meet-the-ai-advisory-expert-group-4).
- **June 2024**: Released the _National Framework for the Assurance of Artificial Intelligence in Government_ governing public-sector AI deployment.
- **September 2024**: Released the [Voluntary AI Safety Standard](https://www.industry.gov.au/publications/voluntary-ai-safety-standard), alongside commencement of the [Policy for the responsible use of AI in government](https://www.digital.gov.au/policy/ai/policy).
- **November 2024**: The [Senate Select Committee on Adopting Artificial Intelligence](https://www.aph.gov.au/Parliamentary_Business/Committees/Senate/Adopting_Artificial_Intelligence_AI/AdoptingAI/Report) published its final report containing 13 recommendations on AI governance and copyright.


## Authors' rights and remedies

### The policy debate

Australian authors have called for dedicated legislation addressing the use of copyright works to train AI systems. Copyright income is a significant source of earnings for Australian writers, and survey research reports that 79% of Australian authors would not permit their existing work to be used to train AI models even if they were paid for it.[^ar_macquarie]

In November 2024 the Senate Select Committee on Adopting Artificial Intelligence recommended that AI developers be required to disclose the use of copyright material in training datasets, and that such use be licensed and paid for.[^ar_senate]

In August 2025 the Productivity Commission's interim report _Harnessing Data and Digital Technology_ proposed a text and data mining exception to the _Copyright Act 1968_ (Cth), operating either as a new fair dealing provision or as a broader exception, permitting the use of copyright works to train AI systems on specified conditions. The Commission did not quantify the benefits of the reform; it asked what the costs, benefits and risks of such an exception were likely to be.[^ar_pc] The proposal was opposed by authors and publishers, on the basis that it would remove the licensing market that the Senate Committee had proposed to create.

The Commission did not carry the proposal into its final report of December 2025, which concluded that 'It is too soon for a TDM exception' and noted that the Australian Government had by then 'explicitly ruled out' one. Recommendation 2.1 asks only that the Government 'monitor the development of AI and its interaction with copyright holders over the next three years', after which the Government 'could establish' an independent review of copyright settings.[^ar_pc_final]

The two positions canvassed in 2024 and 2025 point in opposite directions: one would require payment for training use, the other would permit it without payment. Neither has been enacted, and the current Australian position is to monitor rather than to legislate. For the broader copyright policy context and exceptions framework, see [Australian IP Law: Copyright Background](/ausip/copyrightbackground/) and [Copyright Defences](/ausip/copyrightdefences/).

### The existing framework

The _Copyright Act 1968_ (Cth) gives the owner of copyright exclusive rights including reproduction, communication to the public, and adaptation.[^ar_s31] 'Reproduction' is defined broadly and extends to digital conversion.[^ar_s21] Temporary reproductions made in the course of communication, or as part of a technical process of using a copy, are excluded from infringement only in specified circumstances (see [Australian IP Law: Copyright Defences](/ausip/copyrightdefences/) on ss 43A–43B and 111A–111B).[^ar_43ab] On its face, the reproduction right is engaged by the copying involved in assembling a training corpus.

Three features of the Act nonetheless limit its practical application here.

**Subsistence requires a human author.** Copyright subsists in original works made by a qualified person, which excludes works generated autonomously by a machine. The point is developed at [Generative AI and copyright in popular culture](#generative-ai-and-copyright-in-popular-culture) below, in [Australian IP Law: Copyright Background](/ausip/copyrightbackground/), and in the [Intermediary Liability for Copyright](../intermediaries_copyright/#ai-and-copyright) chapter.

**Proof.** Where a model is trained on a work but does not reproduce it in its outputs, an owner may be unable to demonstrate what was copied, when, or from which source, without disclosure from the developer. This is the practical reason the Senate Committee's transparency recommendation matters: without it, the reproduction right is difficult to enforce even if it is engaged.

**No Australian authority.** No Australian case has yet considered the application of the Act to AI training. In the United States, a District of Delaware court held in February 2025 that a competitor's use of more than 2,200 Westlaw headnotes to build training data for a legal research tool was not fair use. The defendant did not itself ingest the headnotes: a contractor used them to write training material called 'Bulk Memos'. The judge expressly limited the ruling, noting that 'only non-generative AI is before me today', and it was certified for interlocutory appeal; the Third Circuit heard argument on 11 June 2026 and had not decided the appeal as at 1 September 2026.[^ar_reuters] The decision suggests one direction the analysis may take, but it turned on the competitive relationship between the parties and does not settle the position for generative models.

### Available causes of action

Where an owner does establish infringement, the remedies in the Act are available: injunctions, damages, and an account of profits.[^ar_remedies]

**Authorisation.** Sections 36(1) and 101(1) provide that a person infringes copyright by authorising an infringing act. _University of New South Wales v Moorhouse_ established that providing facilities that enable infringement, without taking reasonable steps to prevent it, may amount to authorisation (see [Intermediary Liability for Copyright](../intermediaries_copyright/) and [Australian IP Law: Copyright Infringement](/ausip/copyrightinfringement/)).[^ar_moorhouse] Whether that reasoning extends to the supply of a generative model is untested.

**Safe harbours.** Section 116AC defines a Category A activity as providing facilities or services for transmitting, routing or providing connections for copyright material, or for its intermediate and transient storage in the course of transmission (see [Copyright Safe Harbours](../intermediaries_safe_harbours/) and [Australian IP Law: Copyright Infringement](/ausip/copyrightinfringement/)).[^ar_116ac] The safe harbour scheme was designed for carriage service providers. Whether an AI service that transmits or temporarily stores copyright material falls within it is an open question, and would depend on the function performed rather than on how the service describes itself.

**Contract.** Platform terms of service commonly prohibit scraping. Where a developer has accepted those terms and breached them, the platform — not the author — has the contractual claim, and the remedy is damages or an injunction.

**Breach of confidence.** Where a developer uses material that is not publicly available, such as a subscription database or a proprietary dataset, an action in [breach of confidence](/ausip/breach-of-confidence/) may lie. The information must have the necessary quality of confidence, have been imparted in circumstances importing an obligation of confidence, and have been used without authority to the detriment of the confider.[^ar_coco] Material already available on the open internet will not satisfy the first requirement.

**Moral rights.** Authors have rights of attribution and against false attribution (see [Australian IP Law: Moral Rights and Performers' Rights](/ausip/moralrights/)). Where an AI system reproduces or adapts a work without attribution, or attributes material to an author who did not create it, a moral rights claim is arguable. It is untested in this context.

{: .note }
> Claims in negligence for the economic loss authors suffer from unlicensed training use face substantial doctrinal obstacles in Australian law, which is restrictive of recovery for pure economic loss and reluctant to recognise a duty of care in these circumstances. No such claim has succeeded.

[^ar_macquarie]: Shujie Liang et al, _Australian Authors' Sentiment on Generative AI_ (Report, Macquarie University Business School, May 2025) 7 <https://doi.org/10.25949/T4CB-ZY56>.

[^ar_senate]: Senate Select Committee on Adopting Artificial Intelligence, Parliament of Australia, _Final Report_ (November 2024).

[^ar_pc]: Productivity Commission, _Harnessing Data and Digital Technology_ (Interim Report, August 2025) ('What are the costs, benefits and risks of a text and data mining exception likely to be?').

[^ar_pc_final]: Productivity Commission, _Harnessing Data and Digital Technology_ (Inquiry Report No 111, 10 December 2025) rec 2.1.

[^ar_s31]: _Copyright Act 1968_ (Cth) s 31(1)(a).

[^ar_s21]: _Copyright Act 1968_ (Cth) s 21.

[^ar_43ab]: _Copyright Act 1968_ (Cth) ss 43A–43B, 111A–111B.

[^ar_reuters]: _Thomson Reuters Enterprise Centre GmbH v Ross Intelligence Inc_, No 1:20-cv-613-SB (D Del, 11 February 2025); on appeal, No 25-2153 (3rd Cir), argued 11 June 2026, undecided as at 1 September 2026.

[^ar_remedies]: _Copyright Act 1968_ (Cth) s 115.

[^ar_moorhouse]: _University of New South Wales v Moorhouse_ (1975) 133 CLR 1. The decision is discussed in the [Intermediary Liability for Copyright](../intermediaries_copyright/) chapter.

[^ar_116ac]: _[Copyright Act 1968](https://www.legislation.gov.au/C1968A00063/latest/text)_ (Cth) s 116AC.

[^ar_coco]: _Coco v A N Clark (Engineers) Ltd_ [1969] RPC 41.

## AI as a Regulatory Tool

AI is widely deployed to assist in regulating online activity. Common applications include:

1. **Fraud detection.** Financial institutions use machine-learning models in real time to assess transaction patterns and flag suspected fraudulent activity.[^19]

2. **Spam filtering.** Automated filters use machine-learning models to analyse large volumes of messaging data and identify characteristics, patterns, and anomalies indicative of spam.[^20]

3. **Behavioural pattern monitoring.** Payment platforms such as PayPal monitor user activity patterns to detect anomalous behaviour; if an unusual change in spending patterns—such as a large or out-of-character transaction—is detected, the transaction can be frozen pending user authorisation.[^21]

4. **Content moderation.** Online platforms deploy automated classifiers to detect and action unlawful or policy-violating material at scale, as examined in the case study below.

### Case study: Algorithmic moderation as content regulation

'Algorithmic moderation' refers to the use of automated systems, typically powered by machine learning and AI, to monitor, evaluate, and manage online content. These systems are designed to detect and take action against content that violates platform policies, such as hate speech, misinformation, or non-consensual explicit material. Unlike human moderators, automated systems can process vast volumes of content in real time, making them a central operational tool for large-scale social media networks (see [Regulating Private Intermediaries](/cyberlaw/private_power/#automated-moderation)).

The primary concerns surrounding algorithmic moderation stem from error rates and embedded biases, which can result in the wrongful removal of legitimate expression or the failure to detect harmful material. The consequences of those errors are amplified by the scale of major platforms, where automated classification decisions affect millions of users instantaneously.

While algorithmic moderation can be effective at matching known illegal material, it has consistently struggled to evaluate context-dependent harmful content, particularly where meaning turns on irony, rhetoric, or cultural nuance.[^alg_mod] As with human moderation, automated systems frequently struggle to distinguish harmful speech from legitimate non-mainstream opinion.

## Generative AI and copyright in popular culture

Generative AI systems produce material — images, text, audio — by identifying and reproducing patterns in the data on which they were trained.[^gac_feuerriegel] Outputs may appear original while being shaped by that data, and may closely resemble particular works or the recognisable style of a particular creator. That raises two distinct questions: whether an output infringes copyright in an existing work, and whether the output attracts copyright at all.

### Voice cloning in music

Artificial intelligence has long been used in music production to supply instrumentation a musician cannot play, or to generate sounds that would be laborious to produce by hand. Voice cloning is a different proposition: it produces a synthetic voice that sings or speaks in the likeness of an identifiable performer.[^gac_wells] Where a tool is used not to assist expression but to replicate a particular person's, the boundary between human authorship and machine generation becomes difficult to locate.[^gac_cooper]

{: .example }
> **'Heart on My Sleeve' (2023)**
>
> In April 2023 a track titled 'Heart on My Sleeve', released by an anonymous creator using the name @ghostwriter, circulated widely on streaming services. It appeared to feature vocals by Drake and The Weeknd. Neither performed on it: the vocals were generated using voice cloning, without the involvement or consent of either artist.[^gac_snapes]
>
> Universal Music Group sought and obtained removal of the track from streaming services, characterising it as infringing and as a breach of its contractual and legal rights.[^gac_reed]
>
> The case is analytically awkward. The recorded performances used to train the model are protected, but the output reproduces no particular recording. What it appropriates is the performer's voice and identity — which Australian copyright law and [performers' rights under Part XIA](/ausip/moralrights/) do not protect as such. The claim rests more comfortably on the reproduction involved in training, on contract, or on [passing off](/ausip/passing-off/) and the consumer protection provisions dealing with misleading conduct, than on infringement by the output (see also [Privacy and Surveillance](/cyberlaw/privacy/)).

### Authorship

Copyright has historically protected original works created by human authors through the exercise of skill and judgement. Systems that generate content without human creative input in that sense sit awkwardly within the framework, and jurisdictions have diverged in how they respond.

**Australia.** The _Copyright Act 1968_ (Cth) requires that copyright subsist in an original work authored by a qualified person — an Australian citizen or a person resident in Australia.[^gac_s32] Separately, the courts require a human author: in _Telstra Corporation Ltd v Phone Directories Company Pty Ltd_, the Full Federal Court held that a work produced by a computerised process, without sufficient independent intellectual effort from an identifiable human author, does not attract copyright.[^gac_telstra] A work generated autonomously by a system therefore has no author for the purposes of the Act, and so attracts no copyright, whatever its commercial or cultural value. Where a person uses a generative tool as an aid, the question becomes whether that person contributed sufficient independent intellectual effort to be an author, applying the [originality](/ausip/copyrightsubsp3/#originality) test in _IceTV_. This analysis is set out further in the [Intermediary Liability for Copyright](../intermediaries_copyright/#ai-and-copyright) chapter. (Australian patent law applies a parallel requirement: an AI system cannot be named as an inventor under s 15(1) of the _Patents Act 1990_ (Cth), as held in _Commissioner of Patents v Thaler_ [2022] FCAFC 62 and discussed in [Australian IP Law: Patent Registration](/ausip/patent-registration/#inventorship-and-artificial-intelligence).)

**United States.** The Copyright Office has maintained that protection is limited to works created by natural persons, and has declined to register works generated entirely by AI systems without sufficient human input. In _Thaler v Perlmutter_ a federal district court upheld that position, and the Court of Appeals for the DC Circuit affirmed in 2025, holding that the Copyright Act requires eligible work to be authored in the first instance by a human being.[^gac_thaler]

**United Kingdom.** Section 9(3) of the _Copyright, Designs and Patents Act 1988_ (UK) provides that, for a computer-generated literary, dramatic, musical or artistic work, the author is taken to be the person by whom the arrangements necessary for the creation of the work are undertaken.[^gac_cdpa] The United Kingdom therefore permits copyright to subsist where no human author can be identified, attributing it on the basis of who made the arrangements rather than who exercised creative judgement. The provision was enacted when computer-generated output was rule-based and limited, and its application to modern generative systems has not been tested.[^gac_cooper2]

### The absence of an international position

The Berne Convention does not define 'author', which leaves the question to national law.[^gac_berne] The result is that the same output may attract copyright in the United Kingdom, none in Australia or the United States, and something else again elsewhere — with no reliable way for a creator, user or rights holder to know in advance which applies to a work distributed globally.

Proposals for reform include extending the definition of authorship, creating a separate category of right for machine-generated output, and leaving such output unprotected on the view that copyright's incentive rationale does not apply to it. None has been adopted in Australia.

[^gac_feuerriegel]: Stefan Feuerriegel et al, 'Generative AI' (2024) 66(1) _Business and Information Systems Engineering_ 111.

[^gac_wells]: Bryn Wells-Edwards, 'What's in a Voice? The Legal Implications of Voice Cloning' (2022) 64(4) _Arizona Law Review_ 1213.

[^gac_cooper]: Zachary Cooper, 'The AI Authorship Distraction: Why Copyright Should Not Be Dichotomised Based on Generative AI Use' (Research Paper, Vrije Universiteit Amsterdam, 2024).

[^gac_snapes]: Laura Snapes, 'AI Song Featuring Fake Drake and Weeknd Vocals Pulled from Streaming Services', _The Guardian_ (online, 18 April 2023).

[^gac_reed]: Rachel Reed, 'AI Created a Song Mimicking the Work of Drake and The Weeknd. What Does That Mean for Copyright Law?', _Harvard Law Today_ (online, 2 May 2023).

[^gac_s32]: _Copyright Act 1968_ (Cth) s 32(4).

[^gac_telstra]: _Telstra Corporation Ltd v Phone Directories Company Pty Ltd_ (2010) 194 FCR 142; [2010] FCAFC 149.

[^gac_thaler]: _Thaler v Perlmutter_, No 1:22-cv-01564-BAH (D DC, 18 August 2023), affirmed _Thaler v Perlmutter_ (DC Cir, 2025).

[^gac_cdpa]: _Copyright, Designs and Patents Act 1988_ (UK) s 9(3).

[^gac_cooper2]: Cooper (above).

[^gac_berne]: _Berne Convention for the Protection of Literary and Artistic Works_, opened for signature 9 September 1886, 1161 UNTS 3 (as revised).

[^5]: Stanford University, *Artificial Intelligence Index Report 2024* (2024).

[^6]: *Online Safety (Basic Online Safety Expectations) Determination 2022* (Cth) ("the Determination").

[^7]: *Online Safety Act 2021* (Cth).

[^8]: *Online Safety (Basic Online Safety Expectations) Determination 2022* (Cth).

[^9]: *Privacy Act 1988* (Cth).

[^10]: *Privacy and Personal Information Protection Act 1998* (NSW).

[^11]: *Privacy Legislation Amendment (Enforcement and Other Measures) Act 2022* (Cth).

[^12]: Australian Government Department of Industry, Science and Resources, _Safe and Responsible AI in Australia_ (Discussion Paper, June 2023) <https://storage.googleapis.com/converlens-au-industry/industry/p/prj2452c8e24d7a400c72429/public_assets/Safe-and-responsible-AI-in-Australia-discussion-paper.pdf>.

[^13]: Julian Lincoln, Susannah Wilkinson and Alex Lundie, 'Australian Government Announces Mandatory Regulations for High-Risk AI' (Insight Australia, 18 January 2024).

[^19]: Ravi Sandepudi, 'The Banker's Guide: Using AI for Fraud Detection' (11 March 2024).

[^20]: David Emelianov, 'Advanced Spam Filtering AI', _Trimbox_ (Blog Post, 21 November 2023).

[^21]: Ashtynn Baltimore, 'Is AI Changing Customer Expectations?' (2024) _PayPal Braintree Product Team_.

[^alg_mod]: Dayei Oh and John Downey, ['Does Algorithmic Content Moderation Promote Democratic Discourse? Radical Democratic Critique of Toxic Language AI'](https://doi.org/10.1080/1369118X.2024.2346531) (2025) 28(7) *Information, Communication & Society* 1157.
