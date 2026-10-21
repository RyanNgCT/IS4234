AI Governance and Regulation in Singapore
- Regulation intensities may differ by sector (i.e. retail vs financial institutions)
## Singapore AI Governance Framework
Co-developed by the IMDA and PDPC.
- emphasis of *11 AI ethical principles*

Since it is a framework, it is a **voluntary-based set of guidelines** for practitioners to follow.
- not mandatory requirement to be adopted by practitioners.
### Eleven AI Ethical Principles
#### 1. Transparency
Right to be informed and that the appropriate information is provided to individuals.
#### 2. Explainability
Being able to understand and interpret what the AI system is doing.
#### 3. Repeatability / Reproducibility
If a company is ethical, then they would probably have the appropriate checks in place.
- **Repeatability** $\textemdash$ Ability to *repeat the processes conducted by the AI systems* and obtain the same result.
	- done by the system owner or software developer.
	- ideally, models should
- **Reproducibility** $\textemdash$A third-party can also reproduce out result that one has claimed.
#### 4. Safety
Ensure that AI systems are safe by conducting impact or risk assessments.
- talks about how known risks have been identified and mitigated.
#### 5. Security
Protection from unauthorized access, disclosure, modification, destruction or disruption
- relates to confidentiality, integrity and availability.
#### 6. Robustness
AI is able to function in spite of unexpected inputs.
#### 7. Fairness
No unintended bias is introduced to the system when training and using it.
- AI system makes the same decision even if attributes are changed.
- Data used to train model is representative.
#### 8. Data Governance
Good data governance principles throughout the data lifecycle w.r.t. AI (ref. Lecture 6)
#### 9. Accountability
Proper management oversight of AI system development.
#### 10. Human Agency and Oversight
AI system developed such that will not decrease human's ability to make decisions.
#### 11. Inclusive Growth, Societal and Environmental Well-Being
Beneficial outcomes for people and the planet.
### Guiding Principles
1. **Explainable, Transparent and Fair AI Decisions** $\textemdash$
	- **transparent** to users, who have a right to be informed
	- **fairness**: ensure the AI system does not create discrimination against different demographics

2. **Human-Centric AI Systems** $\textemdash$ emphasis on the application of AI and *not* knowledge exploration of humans.
	- applying technologies to everyday life.
#### Discussion: Should AI advancement / human knowledge be Human-centric?
> *Human-centric* $=$ systems contribute for the good of human society and societal well-being

Advancements in AI **should not** driven by human-centric ideals, but they are ***driven by the curiosity of humans*** $\implies$ also applicable to exploring frontier or novel technologies.
- not driven by human-centric aspirations as it is irrelevant.
- profit or money are secondary considerations.

Debatable. There could be merits to which AI advancement should be human-centric.
#### 1. Explainability, Transparency and Fairness
- **Explain** what the AI system is doing.
- **Transparency** $\textemdash$ right for people to be informed; ensuring that the appropriate information provided to individuals affected by AI systems
- **Fairness** $\textemdash$ 
	- ensure algorithmic decisions don't create discriminatory impacts across different demographic lines.
	- inclusion of monitoring and accounting mechanisms to avoid unintentional discrimination when *implementing* decision-making systems
	- consulting diverse perspectives and demographics when developing systems, applications and algorithms.
##### Discussion: JD.com AI Debt Collection Bot
Is a leading e-commerce platform in China. 
###### Business Areas
Offers *human-machine interaction platform* as a technology service provider. Example of functionalities include:
- online consultation robot
- intelligent voice outbound calls
- intelligent voice response

Want to provide solutions that make out- and in-bound calls more efficient, with the use of robots (that were previously done by human operators). 
- One application of which is ***debt collection*** which utilizes a "use-first-pay-later" model $\implies$ convenient and ideal for consumers but not for merchants.
- Enables the **reduction of risk** for the seller because of the consumers not paying on time or disappearing.
	- Previously, human operators were the ones going after defaulting consumers for payments.
	- Now, the task of debt collection is given to humanoid robots who are trained on human communication features (difficult to tell humans and robots apart because their tone and style is natural).
###### Transparency trade-offs
If we put a disclaimer upfront about the robot calling, then the **effectiveness** of such a call to collect debts *would be diminished* $\implies$ lower psychological effect (consumers can choose to ignore it).,
- urgency of one actually paying he debt given a call from a human operator is much higher.
- we ***face dilemmas*** when implementing such systems (ethical practices vs effectiveness of solutions)
	
For Singapore and China's contexts, companies can not be transparent unless they get **reported to the authorities**.
- the governance of AI in these countries are more relaxed $\implies$ has some flexibilities
- EU's approach is very different from that of Singapore and China.
## Model AI Governance Framework: Four Dimensions
If these 4 dimensions of AI governance is handled to a decent level, then it indicates **reasonable AI governance** by the companies.
- serves as a good benchmark
- for certain startups, then these are not handled so well (in a more chaotic manner)
### 1. Internal Governance Structures and Measures
Formal arrangements must be made to regulate AI at an **institutional level**.
- companies who don't have good governance do this in more of an ad-hoc manner.
#### (a) Require clear roles and responsibilities for the ethical deployment of AI
- formally documented roles, teams, responsibilities and culture of accountability.
- i.e. Governance board in the company including key C-suite executives like CTO, CPO and CDO.
- i.e. *Mastercard AI Governance Council*, which is chaired by Executive VP of AI Centre of Excellence, with members including Chief Data Office, Chief Privacy Officer, CISO, data scientists and business team reps.
#### (b) Risk management and internal control aspects
Formal risk methodology to assess the risks that are associated with AI projects (i.e. through risk impact assessments) and Internal policies to regulate AI usage.
- i.e. *Mastercard AI Project Risk Scoring*, with **initial risk scoring** to determine activity's risk level (including the below) and **periodic risk impact assessment review** to ensure ai activities are formally governed.
	- alignment with corporate initiatives
	- data types and sources utilized
	- impact of AI decisions on individuals
### 2. Determining the Human Involvement in AI-Augmented Decision-Making
About transforming the principles into practice $\textemdash$ Three different approaches are available. Dependent on the probability and severity of harm (based on risk assessments).

1. **Human-in-the-loop** $\textemdash$ every output generated by the AI system must be confirmed by a human being (through human actions).
	- if not examined, then decisions proposed cannot be made without affirmative action by human

2. **Human-out-of-the-loop** $\textemdash$ there is no oversight on execution decisions and the AI is in full control *without option of override*.
	- the work is fully automated in this case.

3. **Human-over/on-the-loop** $\textemdash$ some human oversight is involved and humans serve a monitoring or supervisory role.
	- have the ability to take control of model when it encounters unexpected or undesirable events.

Determining which approach to use depends on the risk management of the company.
#### Formulae
![harm-matrix|250](../assets/harm-matrix.png)
$$
\begin{align}
\text{Risk} &= \text{Impact} \times \text{Likelihood} \\\\
\text{where: } &\textit{Likelihood} = \text{Probability of Harm,} \\
&\textit{Impact} = \text{Severity of Harm}
\end{align}
$$
#### Examples
- operations management $\textemdash$ recommended practices to minimize biases
- stakeholder interaction and communication $\textemdash$ ensure that AI policies and usage are known to both internal and external stakeholders.
#### Discussion: Choosing the Appropriate Level of Human Involvement
> [!fail] Inappropriate for human-out-of-the-loop
> 1. **AI-based disease diagnosis in healthcare**
> 	- Medical Diagnosis must be signed off by a doctor $\implies$ there is harm involved for the patient if an incorrect diagnosis is made.
> 	- ==humans must be *in-the-loop*== to check the diagnosis hypothesis and sign off the "decision".
> <br>
> 2. **AI-based high speed financial trading**
> 	- still considered as high risk as it concerns real money and so ==humans should be *over-the-loop*==.
> 		- we may have illusions are *intelligent* when they are designed by developers who know the trading rules.
> 	- transactions happens in milliseconds, so impossible for humans to keep verifying transactions and be in the loop.
> <br>	  
> 3. **AI-based Autonomous Car Driving in all conditions**
> 	- Autonomous Car industry is progressing rapidly.
> 	- "In all conditions" means that there is no limitation.
#### Discussion: New York Stock Exchange Technical Glitch Incident
Technical Issue halted training for some major stocks and caused Berkshire Hathaway's class A share value to drop by 99.97% (from $627k to $185.10).
- Berkshire Hathaway is the most expensive stock in the world. Due to some system error, their share price dropped dramatically.
- NYSE ended up cancelling the erroneous trades made by high-speed traders where the system glitched.
	- one would assume NYSE has the best maintained systems in the market
- Takeaway: errors may still arise involve human intervention to rectify the erroneous transactions.
#### Discussion: Binance Algorithm Bug
Price of Bitcoin should be listed as USD 65k, but was instead USD8.2k for a certain period of time in 2021.
- caused huge losses for investors
#### Discussion: Tesla Cybercab
Limited ways for passengers to control the vehicle because there is **no steering wheel** or **accelerators/brakes**.
- appears that autonomous vehicles don't need supervision.
- dilemma as to why humans are not given controls to step in when there are issues.

According to Texas state, evaluation of Tesla's Cybercab is only at Level 4 autonomy.

**Driving Automation: ISO/SAE PAS 22736:2021**
- Level 0: No Driving Automation
- Level 1: Driver Assistance
- Level 2: Partial Driving Automation
- Level 3: Conditional Driving Automation
- *Level 4: High Driving Automation* $\textemdash$ indicates the presence of high-driving automation and is able to handle driven in **specific operating zones only**, without the need for human interactions.
- Level 5: Full Driving Automation
### Automation Paradox
> [!note] Automation Paradox
> The **more efficient** the automated system, the *more critical that human contribution* of the operators.
> - humans become less involved, but their **involvement** becomes **more critical.**

When the automation becomes more powerful, then humans are **less involved and trained** in the system. When there are incidents, humans overcome the difficulties brought about by the system.
- make governance at a structural and risk management levels important $\implies$ governance requires multi-dimension collaboration.
#### Example: Boeing 737-8 MAX Crashes
- installation of software (MCAS) to push the nose down automatically
- did not document and mention the new MCAS system to the pilots, with little training provided.
#### Example: flydubai Incident
Sometimes, humans are *even less reliable* compared with machines.
- if we allow humans to override the functionality of machines, can we still trust that they are reliable and not have ill intentions? $\implies$ some people may argue that autonomous cars can be safer than non-autonomous ones.

Governance requires **multi-dimension collaboration** as opposed with a single one-size-fits-all solution derived.

Planes are designed such that humans can override their decisions of flying (i.e. in autopilot).
- need to be able to control risks from human operators who may be causing the problems and that they are unreliable.
- also want to provide the option to override decisions made by flight computers etc.
##### Solving the issues
> [!error] Not so effective measure
> Carefully *screen employees* before they are hired $\implies$ still cannot fully remove the risk in this case.

Have some sort of monitoring systems, then if there are anomalies then the door can be opened by means of remote control.
- proposed to the aviation industry
- Pilots rejected the idea because they don't want to be closely monitored in their work $\implies$ has merits, but feasibility in a concern in practice.
### 3. Operations Management
How to ensure that automation processes are reliable?
#### Data Preparation and Accountability
1. **Understanding Data Lineage** $\textemdash$ knowing the data origin, how it was collected, curated and moved within organization and how data accuracy is maintained over time (if any).

2. **Ensuring Data Quality** $\textemdash$ relates to different aspects including accuracy, completeness, recency, relevance, integrity and usability

3. **Minimizing Inherent Bias** $\textemdash$ addressing both *Selection and Measurement Biases*
	- ==*selection:*== data not fully representative of actual data or environment that the model may receive or work in.
		- removing this enables that the performance of AI systems are equally good across different demographics.
		- i.e. Facial recognition bias in US asylum applications $\textemdash$ training data will perform better in some groups applying for asylum rather than others.

	- ==*measurement:*== data is systematically skewed in one direction due to issues with data collection.

	- ==*historical:*== biases are introduced into models through the historical "representative" data which it has been trained on (see Amazon example below).

4. **Separate datasets** for training, testing & validation

5. **Periodic dataset Reviews and Updates**
##### Discussion: Amazon AI Recruitment Bias
Want to close gender gap in hiring, so they use ***past 10 years of real historical applicant data*** to train their recruiting engine.
- the data is "representative" of the hiring environment for the past decade $\implies$ does not really concern itself with selection bias.
	- included all the CVs of applicants, the outcome of their job applications and the roles that they obtained (if any).
	- found that for SWE roles, men outnumber women.

- Even though gender information was **not provided** for applicants, but the AI engine *can still infer* that the applicant's gender from keywords and peripheral cues like `women's`.
	- AI engine picked up women-oriented associations and penalized female applicants.
###### Identifying the Type of Bias
Not so much about measurement bias, because *no measurement is done*.
- "objectively" read what is written on the CV.

Is more concerned with <b><u>Historical Data Bias</u></b>.
- could be due to discrimination in society, like maternity leave $\implies$ bias is already incorporated in the training data of the model.
- Amazon should **intentionally fix the historical bias** by either pulling up the employment rate of females or using detour ways to ensure that the bias is less embedded within the training data.
#### Algorithms
Aim to ensure that algorithms are **fair** and **not create unintentional biases** $\textemdash$ usually black-box and are ***not disclosed to outsiders***, so it is hard to identify the problems within these algorithms.
###### Properties
1. **Explainability** $\textemdash$ ability to explain how deployed AI model algorithms function or how the decision-making process influences its predictions.
2. **Repeatability/Reproducibility** $\textemdash$ ability to consistently perform actions or make a decision given the same scenario.
3. **Robustness** $\textemdash$ ability to cope with errors during execution and erroneous inputs.
	- i.e. use of white-box adversarial examples to generate alterations to mimic graffiti on stop signs.
4. **Regular Tuning** $\textemdash$ refreshing models based on updated training datasets.
5. **Traceability**
6. **Auditability**
##### Discussion: Racial Bias in Healthcare (Paper published in Science)
In one of the US's healthcare system widely-used algorithms, they use **historical health costs** as a *metric to profile patients*. Research Team found issues with this.
- provide recommendations for doctors to make *relevant healthcare decisions* $\implies$ algorithm's output can potentially affect the doctor's decisions (and hence bias can be transferred).
- health costs is used as a proxy for determining healthcare needs of patients.
	- for patients who **spend more**, they are **deemed to be physically healthier** $\implies$ it is an unfair algorithm.
	- health cost is **heavily dependent on one's spending power** and financial influence, but this does not indicate the *health needs* of a patient (even if we compare two equally sick patients).

If there is no research teams to **investigate biases introduced into commercial algorithms**, then it is hard to prevent harm that could potentially be inflicted by these algorithms.
- companies designing these algorithms don't actually intention to discriminate a particular group
- however various reasons like convenience and data availability would introduce biases into the training data.
##### Discussion: Meta AI-Driven Layoff Algorithms
26 Meta employees sued the company for allegedly using AI systems to select people to lay off (disproportionately based on medical, family or parental leave)
- use **algo-related metrics** like *keystore and activity-monitoring data*, *AI token usage* and *algorithmically assisted performance rankings* to determine who to lay off ("indicators of productivity").
	- employees feel like these metrics are biased.
- these metrics cannot be fulfilled by employees on leave or if they have some form of disability $\implies$ unable to hit this productivity KPI set out by Meta and are inherently disadvantaged.
	- unproductive employees are "sacrificed" because they are a **cost centre** to the company.

26 employees are currently still employed in Meta.

We don't have the full picture based on the metrics/criteria used to determine who to lay off.
### 4. Stakeholder Interaction and Communication
Treating Stakeholders well and fairly in the company.
#### General Disclosure
Encouraged to provide general information about **whether AI is used in one's products and services**.
- how AI decision may affect an individual consumer and whether AI decisions are reversible

Recommended, but not mandatory $\implies$ Local SG companies **don't need to formally inform consumers** about the use of AI in products.
#### Option to Opt Out
By default, the option can be to opt-in but we **provide the mechanism** to disable it.
- may be seen as a trap by some consumers who are uncomfortable with AI decision-making.
- depends on companies, up to them to decide whether they might want to handle or reject such opt-out requests.
- i.e. *Home Loan Application for a Bank* $\textemdash$ task of importance that will affect consumer's interests.
	- AI is often used to assess the suitability of users in taking up a home loan.
	- It is reasonable for banks to provide a human officer to check this.

- i.e. Auto-matching algorithm in ride-hailing applications
	- consumers may come up with unreasonable requests like manual matching used instead of doing things with the AI $\implies$ not very technically feasible in this case.

<u>Several factors to consider</u>
- ==degree of risk or harm==
- reversibility of decision
- ==availability of alternative== decision-making mechanisms; costs/trade-offs of alternative mechanisms
- complexity and inefficiency
- ==technical feasibility==
#### Communication Channels*
Channels available for consumers to provide feedback and ask for clarifications from the company.
#### Acceptable User Policies (AUPs)*
Help to reduce the company's liability (i.e. a form of due diligence when shit happens)
#### Discussion: HSBC AI Governance in Loan Applications
Governance framework aims to enable optimal benefits to customers, while keeping them protected from potential harm arising from unmanned used of emerging technologies.

1. Roles and Responsibilities are set up
2. Have their own Model Risk Management Framework
#### Discussion: Standard Chartered Responsible AI
Standard Chartered AI Framework.

## Model AI Governance Framework for Generative AI
Fundamental principles reflecting human rights are the same, in terms of cybersecurity and safety arrangements.
### AI Verify
Done by IMDA.
### 1. Accountability

### 2. Data
- **Trusted Use of Personal Data**
- **Balancing Copyright with Data Accessibility** $\textemdash$ some effort is spent to ensure that model training data is not involved in copyright issues.
	- i.e. New York Times used GenAI to write their articles, and then when users prompt for similar articles, similar text is outputted $\implies$ copyright issues since drafts should not be used for model training.
	- i.e. Stability AI allegedly used Getty Images' copyrighted images to produce similar results.
### 3. Trusted Development and Deployment

#### Development: Baseline Safety Practices

#### Disclosure: Transparency

#### Evaluation: Benchmarking and Red Teaming

### 4. Incident Reporting

### 5. Testing and Assurance

### 6. Security

### 7. Content Provenance
Requires some arrangements to determine if content is of genuine quality or actually generated by AI.
- Digital Watermarking 
- Cryptographic Provenance
	- Coalition for Content Provenance and Authenticity (C2PA) $\textemdash$ track and verify digital content through some kind of watermarking
#### Discussion: Apple Reference Image
Feature can be enabled or disabled.
- by default, it can be verified if the image is genuinely from the phone itself or generated by AI $\implies$ done on a sensor/pixel implementation level
	- sort of like non-repudiation

Also references C2PA standard on content provenance.
### 8. Safety and Alignment R&D
After the release of GenAI, then there is a greater emphasis on safety w.r.t. GenAI.
- controlling of GenAI keeps pace with the potential risks including current and future catastrophic risks.
- deployment of models are aligned with human interests.
#### Discussion: Anthropic Alignment Group
Alignment reports from Anthropic.
- whether humans can still control AI.
- for companies with frontier models, they should have an alignment team.

UTAustin Alignment course.
- Prof wants to teach the relevant mathematical proving methods.
- curriculum should also be updated to reflect AI alignment theory.
### 9. AI for Public Good

## Model AI Governance Framework for Agentic AI
Comprehensive Guide for Enterprise for deploying Generative AI responsibly.
### Four Dimensions of Responsible Agentic AI Deployment
1. Assess and Bound the Risks Upfront
2. Make Humans Meaningfully Accountable
3. Implement Technical Controls and Processes
4. Enable End-User Responsibility
#### Discussion: Dayos Agentic AI Governance
Starting with a tier-based risk management approach.
- bounding agentic actions by risk level in IT management.

## MAS AI Governance
For more heavily regulated sectors, there has been more effort to deal with AI Governance.
### FEAT Principles for AI and Data Analytics (AIDA)
1. Fairness
2. Ethics
3. Accountability
4. Transparency

### FEAT Principles Assessment Methodology

#### Four FEAT Areas and Fourteen Principles

#### Assessment Methodology Checklist: Appendix A
Checklists detail the expectations and requirements.
- Step 0: Principles to Practice
- Step 1: Define System Context and Design
- Step 2: Prepare Input Data
- Step 3: Build and Validate
- Step 4: Deploy and Monitor

### MAS AI Risk Management: Good Practices
Key Areas include:
- Oversight of AI Risk Management
- Key AI Risk Management Systems, Policies and Procedures
- AI Life Cycle Controls, Capabilities and Capacities

#### Discussion: Is Singapore's AI Governance Framework Sufficient and Appropriate?
Try not hinder innovation.
- works for present needs, but tighter cross-border coordination is required.

SG wants to develop itself as an AI hub
- If we make the environment too regulated, then AI companies may not choose it as a starting point $\implies$ trade-offs between stringent regulations and flexibility offered to companies.
- Framework has limitations in enforcement, accountability and protection against emerging AI risks.

Voluntary nature and rapid deployment of Agentic AI create gaps $\implies$ more requirements required for those in CII sectors?



