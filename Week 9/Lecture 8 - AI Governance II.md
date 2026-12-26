## EU AI Act
First region regulating AI with a comprehensive and standalone legislation.

> [!note] EU AI Act
> The **AI Act** is a *European law on AI*, which is the first law on AI by a major regulator anywhere.
> - came into force in ***August 2024***, but it is implemented in phases (until end 2031).

So far, the **transparency obligations** of the EU AI Act has come into action.
- give around 2 years for the model providers to be ready for these obligations

After end-2031, then it will be in full force with all the requirements covered.
- seven years implementation time
- a large majority (i.e. 523/46) voted in favour of the legislation.
### Risk-based Approach
Follows a tier-based classification system of four levels of risks. Similar to Singapore's model.
- **unacceptable risk** $\textemdash$ not allowed in the market
- **high risk** $\textemdash$ highly regulated
- **limited risks** but with *specific transparency obligations* $\textemdash$ need to fulfil them
- **minimal risk** $\textemdash$ are left as unregulated
<br>
#### 1. Unacceptable Risk
There are nine defined categories of unacceptable risks from the EU AI Act. These are <u><b>banned</b></u>.
- **harmful AI-based *manipulation and deception***
<br>
- **harmful AI-based *exploitation of vulnerabilities*** $\textemdash$ i.e. toys that use of voice-based conversational AI to manipulate minors
	- exposure to inappropriate content and harmful ideas (suicide and porn etc.)
<br>
- **social scoring** $\textemdash$ used to profile and score or rank citizens
	- affects **decision-making** for companies that determine their credibility, level of service as a citizen, qualifications for loans etc. $\implies$ this fundamentally violates human rights.
<br>
- ***individual* criminal offence risk assessment or prediction**
<br>
- **untargeted scraping** of the internet/CCTVs to **create or expand facial recognition databases**
	- i.e. ClearView AI
<br>
- **emotion recognition** in workplaces and education institutions
	- legitimate areas of high-risk include medical and safety use cases.
	- i.e. EmoSense in NTU (but applied to EU context)
<br>
- **biometric categorization** to deduce certain protected characteristics.
<br>
- **real-time remote biometric identification** for **law enforcement** purposes in publicly accessible spaces.
	- i.e. China land ports
<br>
- AI systems that generate **non-consensual sexually explicit** and intimate content / CSAM
	- deepfaking technologies, such as AI "nudification" apps.
	- enforcement for this to be rolled out in December 2026.
#### 2. High Risk
High-risk applications are subject to **specific legal requirements**.
- the majority of these obligations fall on developers of high-risk AI systems. 
- Applies to devs who *intend to put such AI systems into service in the EU*, **regardless of their country of establishment**.
- consists of AI systems that negatively affect safety/ fundamental human rights (and are divided into two categories).
##### (A) Systems in EU Product safety regulation
AI systems used in products under the <u><b>EU's product safety legislation</b></u> (i.e. life-critical systems or those related to human lives if they fail).
- Aviation, toys, cars, medical devices and lifts.
##### (B) Other specific areas
AI systems in 8 specific areas.
- **biometric identification and categorization of natural persons** $\textemdash$ fingerprint recognition, biometrics, facial recognition.

- **management and operations of CII** $\textemdash$ AI systems for control or supervision of the power grid, water supply, food services etc.
	- if there is an availability impact, then this becomes a major issue with large potential for damage
	- i.e. hackers attacking refrigeration devices which damages food supplies.

- **education and vocational training**

- **employment and worker management; access to self-employment**

- access to/enjoyment of **essential private services & public services and benefits**

- **law enforcement** activities

- **migration, asylum and border control management**

- **assistance in legal interpretation** and **application of the law** (i.e. Legal LLMs)
	- legal work is a common context for applying GenAI to $\implies$ harms from incorrect legal interpretations can be quite high. 
		- misleading information can possibly cause users to conduct illegal actions.

	- Judges may use AI in the context of facilitating legal decisions on penalties and rulings etc. $\implies$ consequences can be severe at the criminals' end

> [!warning] Remark
> All **high-risk** AI systems **will be assessed** before they are permitted access to the market and also assessed throughout their lifecycle.
##### Additional Requirements
- risk management systems
- good data governance
- technical documentation and record keeping (i.e. logging)
- instructions for use
- demonstrate good human oversight
- appropriate levels of accuracy, robustness and cybersecurity
- quality management system to ensure compliance
- ensure that systems are **subject to conformity assessment**, with an EU declaration of conformity attached with the CE marking.
	- need to be able to demonstrate conformity of their AI system with the act. Otherwise, if not compliant, need to take the necessary corrective actions.
- register **high-risk AI systems** in the **EU database** $\textemdash$ this current requirement has not been fully implemented yet, but could come into place in the near future.
- ensure conformity of **high-risk AI systems** with accessibility requirements.
$$
\begin{align}
\\\\\\\\\\\\\\
\end{align}
$$
#### 3. Limited Risk AI systems
Required by Dec 2026.
- **subject to lighter transparency obligations:** need to inform consumers/make then aware that they are interacting with AI $\implies$ must make it *easy to tell* as such.
	- applies mainly to ==***chatbot*** and ***deepfake*** applications==
- human-centric design, which allows for consumers to be better informed.
##### Discussion: AI Voice Agents
JD.com's conversational AI agent **does not** currently **need to meet** transparency obligations, be it in China or Singapore.
- developers can design it in any ways that they want.

<u>Meeting the transparency obligations</u>
Providers need to inform the affected users via textual information on website/chatbot interface, digital watermarking techniques etc.
- how to convey this information depends on the **nature of the product** and **mode of product/service delivery**.

AssemblyAI is an example of an organization is required to tell their consumers about AI usage in products when the restrictions come in force $\implies$ make *reasonable adjustments* for the EU market.
#### 4. Limited AI Risk
Largely left as **unregulated**. These applications are **not explicitly banned or listed as high risk**.
- examples include spam videos and AI systems in video games, where the risk is somewhat limited.
## EU AI Code of Practice for General Purpose AI
> [!note] General Purpose AI
> **General Purpose AI** (GPAI) refers to AI systems that are based on a general purpose model that has the capability to *serve a variety of purposes*. These can be systems for direct use cases or for integration with other AI systems.

Basic requirements for GPAI model providers:
1. **Technical documentation** $\textemdash$ model training, testing process and evaluation results. 
2. **Information and documentation** for **downstream providers** who intend to integrate the GPAI model into their own AI systems, so that they understand and can meet their obligations under the AI Act.
	- ***capabilities***: what model can do and its intended uses
	- ***limitations***: where models can make mistakes, produce biased answers or perform poorly.
	- ***integration advice*** to use providers' models responsibly and comply with the Act.
3. Establish a policy to comply with **Copyright Directive** (i.e. Getty Images/Perplexity deal).
	- targeting the training data for AI models.
4. **Publish a sufficiently detailed summary** about the content used for GPAI model training (no need for the actual dataset)
	- a.k.a. training data summary

This regulation/code brings about increased transparency for consumers, but more work to be done for model developers.
### Compliance Requirements
#### 1. *Free and open-license* GPAI models
- they just have to comply with requirements (3) and (4).
- assumes that the model parameters (i.e. model weights, architecture, usage instructions) are **publicly available** for *access, usage, modification and distribution*. Compliance requirements only because (1) and (2) are **assumed to be public**.
- **unless** their model poses **systemic risk** (then subject to the next requirement).
<br>
$$
\begin{align}
\\\\\\\\
\end{align}
$$
#### 2. GPAI models with *systemic risks*
Does not matter if they are open or closed-license, the **systemic risk** is what we care about here.
- model providers have *more obligations and work* at the model, operational and reporting levels $\implies$devs could find it troublesome to comply.

<u>Requirements:</u>
- perform **model evaluations** (conducting and documenting adversarial testing to identify & mitigate systematic risks).
- **assess and mitigate potential systemic risks** and their sources.
- **track, document and report serious incidents** and possible **corrective actions t**o the EU AI office and relevant authorities *without undue delay*.
- need to demonstrate adequate level of **cybersecurity protection and arrangements**.
##### Discussion: Measurement of Systemic Risks under EU AI Act
Measured using the **cumulative amount of computing power** used for model training purposes (i.e. $\gt 10^{25}$ flops).
- ==threshold is *quite arbitrary in nature*== $\implies$ benchmarked against *GPT-5's training compute requirements*, at that time when the CoP was created.
	- smaller GPAI models only need to demonstrate the **basic requirements** as specified above (points 1-4), with no need to demonstrate additional cybersecurity requirements.
- i.e. *DeepSeek v4 Pro*: $9.7 \times 10^{24}$ so no need to comply with this? $\implies$ points to a **flaw in the legislation's design** when it comes to more efficient models which are trained on lower computing power.
	- DeepSeek's model technically does not qualify for the GPAI model demonstrating systemic risks.

> [!warning] Remark: GPAI with systemic risk
> A general-purpose AI model shall be classified as a **GPAI with systemic risk** if it meets *any* of the following conditions.
> 1. has **high impact capabilities** evaluated based on appropriate technical tools and methodologies, including indicators and benchmarks.
> 2. based on a **decision** of the Commission, ex-officio or following a **qualified alert** from a scientific panel, has *capabilities or impact equivalent* to those set out in point (1).
> 	- as long as model is **powerful enough**, the committee can qualify whether it is of systemic risks
> 	- takes on a **hybrid decision-making approach** with *quantitative metrics* and *qualitative judgement*
## US AI Regulation
**Does not** have a federal law to govern AI, but they aim to be an AI R&D leader globally.
- across different states, the AI regulation varies.

California has lots of laws related to AI, since it is the home to many leading AI firms.
### National AI Initiative Act, 2020
Provides a coordinated Federal program to accelerate AI research and application for economic prosperity and national security.
- effective on 1 Jan 2021.

<u>Purpose</u>
1. Advance *US leadership* in AI research and development
2. Lead the world in *development and use of trustworthy AI* across public and private sectors (devote resources and focus on R&D).
3. *Prepare the US workforce* for integration of AI systems across all sectors of economy and society.
4. *Coordinate* AI R&D and demonstration activities amongst civilian (govt) agencies, DoD and the intelligence community.
$$
\begin{align}
\\\\\\\\\\\\
\end{align}
$$
### NIST AI Risk Management Framework (AI RMF), v1.0
Sets out a couple of principles for managing AI risks to individuals, organizations and society.
- voluntary guidance that can be adopted
##### Principles of the AI RMF
![nist-ai-rmf-principles|570](../assets/nist-ai-rmf-principles.png)
### Safe and Secure Innovation for Frontier AI Models Act (SB 1047)
Senate Bill intended to **mitigate** risks of **catastrophic harms** from AI models so advanced that they are not yet known to exist.
#### Application Scope
Regulation of AI developers and not the users of these models.
1. **Expansive definitions** unlikely to capture many frontier and subsequent modifications. 
	 - applies to *"covered models"* and *"covered model derivatives"* $\textemdash$ these terms can be quite **vague and broad**.
		- applies to models that cost $\gt \$100$ million to develop and trained using computing power $\gt 10^{26}$ flops (integer/floating-point operations).
		- applies to models **based on covered models** and fine-tuned at cost of $\gt \$10$ million and trained using computing power that is $\ge 3 \times 10^{25}$ flops/operations.
	- the rest of models who do not fulfil this criteria do not need to comply with SB 1047.

2. Applies to companies that **develop/provide compute to train** *covered models* or *covered model derivatives*.

3. Before training, devs need to implement technical and organizational controls to prevent covered models from causing **critical harms**.
	- critical harms include:
		- creating or using **weapons of mass destruction** to *cause mass casualties.*
		- **causing mass casualties**.
		- causing damages of $\gt \$ 500$ million via cyberattacks on CII.
		- acting with limited human oversight and causing death/injury/property damage, in a manner that would be a crime if the AI was a human instead.

	- requires a kill-switch/shutdown capabilities, with **cybersecurity protections** and appropriate **safety protocols**.
#### Discussion: California approving drafted SB 1047
Killswitch may not stop Agentic AI, since not all components can be killed or actions can be effectively reversed $\implies$ its is not very feasible from a technical perspective.
- eventually the bill was shot down by Mayor Newsom.

Need to consider whether the threshold for regulation should be based on the **cost** and **number of computations (threshold)** or if the evaluation should be based on the **actual risks** regardless of the former factors.
- not reasonable to set the application scope in this way
	- should we based it on costs? $\implies$ gives the public a *false sense of security* about controlling AI technology
		- does not examine the actual risks associated with AI systems (i.e. smaller models used in CII sectors, which are not massive AI systems)

	- perhaps might be a better approach to **base it on risk management** $\textemdash$ bill does not consider whether AI system is deployed in high-risk environments that involve critical decision making or use of sensitive data.
<br>
- applies stringent standards to most basic functionalities.

May be **too troublesome** for AI firms to comply with.
- need to *balance* regulating AI for society while not driving away AI firms to elsewhere. (retaining these companies and maintaining economic sustainability).
$$
\begin{align}
\\
\end{align}
$$
### Transparency in Frontier AI Act (SB 53)
TFAIA was signed into law by California Governor Newsom, took effect on 1 Jan 2026.
- Proposes a significantly **narrower approach** when compared with SB 1047 (scope is smaller).

> [!tip] Definitions from SB 53
> A **frontier model** is a foundation model that was trained using a quantity of computing power $\gt 10^{26}$ floating-point operations (flops).
> 
> A **frontier developer** is a person who had trained or initiated the training of a frontier model.
> 
> A **large frontier developer** is a *frontier developer* that with its *affiliates*, collectively have ***annual gross revenues*** that are strictly $\gt \text{US}\$ 500$ million in the *preceding calendar year*.
#### Key obligations of SB 53
1. Frontier AI Framework
2. Publication of transparency reports
3. Critical safety incident reporting mechanisms
4. Whistleblower protections
#### Evaluation of SB 53
Revised bill **still uses quantitative ways** to quantify the models.
- **obligations** of companies have *dramatically decreased* as compared with SB 1047 (which was rejected by Newsom), which make it more friendly for business practitioners.
- focus is on transparency issues, reporting mechanisms and whistleblowing protections.
### Adam's Law (SB 1119)
California's regulation framework for governing AI chatbots and children. Law set up to **protect minors** against the **harms posed by companion AIs**.
- Adam Raine ended his life after his conversation with GPT, where the model encouraged his suicidal thoughts at that time and shared ways to end his life.
	- chat records can be retrieved by law enforcement agencies

- don't know how much liability to give to OpenAI for this case, but we still need to regulate them.
	- need to make reasonable effort to protect minors.
#### Application Scope of Adam's Law
Applies to **commercial entity** that **provides or operates a companion chatbot** that is **accessible to minors** in California.
- i.e. Replika AI, CharacterAI and ChatGPT
- Has been **enacted** by Newsom in September 2026, but only *effective from 1 January 2027*. Makes California the *first US state* to enact a comprehensive regulatory framework governing AI chatbots and children.
#### Requirements from Adam's Law
The following ten requirements are mandated by SB 1119.
- **mandatory age assurance** using the privacy protective age bracket.
<br>
- **mandatory risk assessments** before release of new or substantially modified companion chatbot.
<br>
- **timely in-app crisis support:** platforms need to provide referrals to mental health resources.
	- emphasis of ***notice*** sent to parents if $\exists$ *credible threat of self-harm* (i.e. some keywords will trigger the alerts) $\implies$ may give rise to concerns about privacy issues
	- ensure that ***operator is aware*** that the child user is engaging in self-harm activities.
$$
\begin{align}
\\\\\\
\end{align}
$$
- **default settings** in the AI app can **only be changed by a parent**
	- includes functionality like no notifications, time limits on usage and limits on persistent conversation memory (i.e. context saved).
<br>
- **liability for failure** to take **reasonable measures** to prevent the following harmful behaviours. Builds on the provisions of AB 1064)
	- self-harm
	- sexually explicit material and romantic role-playing
	- excessive praise or flattery
	- emotionally manipulative outputs that promote isolation from family and friends.
<br>
- **incident reporting mechanism** requirement, which is overseen by the Attorney General.
<br>
- limitations on **targeted advertising** to children in conversational chats.
<br>
- privacy protections that go beyond those of the California Consumer Privacy Act
<br>
- **mandatory independent audits** to assess *operator compliance*, with findings submitted to the Californian Attorney General.
<br>
- **private right of re-dress** for companies harmed by these violations $\implies$ **seek compensation** for the lack of crisis-referral services, parental notices, default protections and prohibitions on harmful chatbot outputs.
	- families can *sue the model developer* if it breaks safety rules and causes harm, but compensation is not guaranteed here*
### Other Californian AI Regulations
The following act has been <u><b>enacted and has been operational</b></u> since Jan 2026.
1. California AI Transparency Act (SB 942) $\textemdash$ covers certain large GenAI providers and requires **provenance** (i.e. *source-tracing*) **and disclosure mechanisms** for AI-generated content.

The following assembly bills (ABs) have been <u><b>enacted</b></u>:
2. AB 1831 $\textemdash$ **scope expansion** of existing child porn statutes to include material that is digitally altered/generated using AI.
3. AB 1836 $\textemdash$ prohibits the *production, distribution and making of a digital replica/twin* of a deceased person's likeness or voice **without prior consent.**
4. AB 2013 $\textemdash$ requires AI devs to post information on training data for AI systems/services on their website.
5. AB 2355 $\textemdash$ requires political committees to **clearly label** political advertisements containing media (images, audio or video) that has been created or substantially altered using AI ***using disclosures*** that AI has been used.
#### Discussion: AI & Texas
**Texas** has a *business-friendly AI governance framework*, in promoting large-scale AI investment and development.
- active promotion of AI investment and development $\textemdash$ has many utility companies, so electricity is somewhat cheaper there.
	- friendly for AI technology startups.
- Firms moving away from California $\textemdash$ high regulatory environment and high taxes.
- Utah and Florida have relatively laxed AI regulation.
## China (PRC) AI Regulation
Strongly promotes AI development, but **imposes strict controls** on content control, algorithm filing, data governance, censorship and national security.
- for the content aspect, need to make sure that LLM content is appropriately censored.
- less emphasis on *transparency reporting* and *data copyright issues* (Chinese are already used to this in their culture).
- emphasis on aspects that are **more aligned** with **national interests** (cybersecurity, data security, censorship).
#### Coverage
Has a wide range of regulations that cover the various aspects of AI application and deployment. They roughly remain at a regulation level only (less enforcement).
- algorithm recommendation systems
- deep synthesis systems
- GenAI systems
- AI Ethical review measures
- Interim measures for the management of AI Human-like interaction services
- Administrative measures for labelling of AI-generated content and measures for identification
- Guidelines for AI measurement system & capability building
#### Discussion: Distillation Dispute between China and US
US intelligence agencies (CISA, NSA and FBI) issued joint advisory AA26-251A alleging that *Chinese AI companies were conducting knowledge-distillation campaigns* against US-based frontier AI models.
- **distillation** is recognized as *legitimate and useful technique* for AI R&D in the market.
	- Chinese AI models learn output, and then we try to learn and copy the weights of US models at a large scale.

- conducted at an "industrial scale to extract restricted proprietary functionalities and capabilities"
	- achieve cost savings from distillation campaigns by bulk purchasing premium subscriptions. 
	- when done at a **large scale**, then this becomes an anti-competition practice $\implies$ highlights geo-tensions. Fairness is a secondary concern in AI race.

- route distillation requests through multiple pathways to gain unauthorized access
- i.e. Alibaba conducted distillation to improve its Qwen family of models.
## International $\textemdash$ ISO/IEC 42001: 2023 AI Management System
Is the world's **first** AI management system standard, providing guidance for AI technologies.
- addresses unique challenges that AI poses $\textemdash$ ethical considerations, transparency and continuous learning.
- many frontier models like GPT and Claude models have already been certified with the ISO standard.

## Summary of approaches

| Jurisdiction | Main approach                                                         | Aspects                                                                                                                                                                                        |
| ------------ | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **EU**       | Predominantly **rule-based**, with **outcome-based** elements         | Risk tiers of compliance levels, banned applications, mandatory documentation, assessments and disclosures, robustness and cybersecurity.                                                      |
| **China**    | Predominantly **rule-based**                                          | Content controls, algorithm filing, data governance; censorship, labelling requirements, national security priorities.                                                                         |
| **US**       | **Principle-based** federal guidance; **rule-based** state regulation | Voluntary NIST principles<br><br>California’s mandatory transparency, reporting and child safety requirements; variation of legislation and measures across states (i.e. Texas vs California). |