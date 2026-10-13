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
Leading e-commerce platform in China. 
##### Business Areas
Offers *human-machine interaction platform* as a technology service provider. Example of functionalities include:
- online consultation robot
- intelligent voice outbound calls
- intelligent voice response

Want to provide solutions that make out- and in-bound calls more efficient, with the use of robots (that were previously done by human operators). 
- One application of which is ***debt collection*** which utilizes a "use-first-pay-later" model $\implies$ convenient and ideal for consumers but not for merchants.
- Enables the **reduction of risk** for the seller because of the consumers not paying on time or disappearing.
	- Previously, human operators were the ones going after defaulting consumers for payments.
	- Now, the task of debt collection is given to humanoid robots who are trained on human communication features (difficult to tell humans and robots apart because their tone and style is natural).
##### Transparency trade-offs
If we put a disclaimer upfront about the robot calling, then the **effectiveness** of such a call to collect debts *would be diminished* $\implies$ lower psychological effect (consumers can choose to ignore it).,
- urgency of one actually paying he debt given a call from a human operator is much higher.
- we ***face dilemmas*** when implementing such systems (ethical practices vs effectiveness of solutions)
	
For Singapore and China's contexts, companies can not be transparent unless they get **reported to the authorities**.
- the governance of AI in these countries are more relaxed $\implies$ has some flexibilities
- EU's approach is very different from that of Singapore and China.
## Model AI Governance Framework: Four Dimensions

### 1. Internal Governance Structures and Measures

#### Clear Roles and Responsibilities

##### Example: Mastercard AI Governance Council

#### Risk Management and Internal Controls

##### Example: Mastercard AI Project Risk Scoring

##### Periodic Risk Impact Assessment Reviews

### 2. Determining the Human Involvement in AI-Augmented Decision-Making
- internal governance structures and measures
- determining level of human involvement in AI-augmented decision making
- operations management $\textemdash$ recommended practices to minimize biases
- stakeholder interaction and communication $\textemdash$ ensure that AI policies and usage are known to both internal and external stakeholders.

Three different approaches are available.

1. **Human-in-the-loop** $\textemdash$ every output generated by the AI system must be confirmed by a human being.
	- if not examined, then decisions proposed cannot be made without affirmative action by human

2. **Human-out-of-the-loop** $\textemdash$ there is no oversight on execution decisions and the AI is in full control without option of override.

3. **Human-over/on-the-loop** $\textemdash$ some human oversight is involved.

How we determine which approach would be used determines on the risk management of the company.
#### Discussion: Choosing the Appropriate Level of Human Involvement
Medical Diagnosis must be signed off by a doctor $\implies$ there is harm involved.
- humans must be in the loop

For high-speed financial trading, still considered as high risk.
- humans should be over the loop in this case.
- transactions happens in milliseconds, so impossible for humans to keep checking.
#### Discussion: New York Stock Exchange Incident
Technical Issue halted training for some major stocks and cause Berkshire Hathaway share value to drop.
- NYSE ended up cancelling the erroneous trades by high-speed traders
- errors may still arise that involve human intervention.
#### Discussion: Binance Algorithm Bug
Price of Bitcoin should be listed as USD 65k, but was instead USD8.2k
#### Discussion: Tesla Cybercab
Limited way for humans to control the vehicle because there is no steering wheel or accelerators/brakes.

According to Texas state, the Cybercab is only at Level 4.

**Driving Automation: ISO/SAE PAS 22736:2021**
- Level 0: No Driving Automation
- Level 1: Driver Assistance
- Level 2: Partial Driving Automation
- Level 3: Conditional Driving Automation
- Level 4: High Driving Automation $\textemdash$ high-driving automation and is able to handle driven in specific operating zones only.
- Level 5: Full Driving Automation
#### Automation Paradox
> [!note] Automation Paradox
> The more efficient the automated system, the *more critical that human contribution* of the operators.
> - humans become less involved, but their **involvement** becomes **more critical.**

When the automation becomes more powerful, then humans are less trained. When there are incidents, humans fail to find out the issue.
- make governance at a structural and risk management levels important $\implies$ governance requires multi-dimension collaboration.

**Example:** Boeing 737-8 MAX
- installation of software (MCAS) to push the nose down automatically
- did not document the MCAS issue for pilots.

Sometimes, humans are even less reliable compared with machines.
- if we allow humans to override machines, can we still trust that they are reliable and not have ill intentions?
#### Example: flydubai Incident
If there are clear instructions from the pilot, the plane will follow.
- when the issue is with the human operator, then it is difficult to solve.

Have some sort of monitoring, then if there are anomalies then the door can be open.
- Pilots reject the idea because they don't want to be closely monitored in their work.
### 3. Operations Management

#### Data Preparation and Accountability
1. Understanding Data Lineage
2. Ensuring Data Quality
3. Minimizing Inherent Bias: Selection and Measurement Bias
	- Try to ensure that training data is as representative as possible of different demographic groups.

4. Separate Training, Testing and Validation Datasets

5. Periodic Dataset Reviews and Updates
#### Discussion: Facial Recognition Bias

#### Discussion: Amazon AI Recruitment Bias
Want to close gender gap in hiring, so they use past 10 years of real historical applicant data to train their recruiting engine.
- the data is somewhat "representative" of the hiring environment $\implies$ does not really concern selection bias.
- no such gender data is provided for applicants, but the AI engine can infer that the applicant's gender from keywords and peripheral cues like `women's`
	- AI engine penalized applicants who were women.
##### Identifying the Type of Bias
Not so much about measurement bias, because no measurement is done.

Historical data bias.
- discrimination in society, like maternity leave $\implies$ bias is already incorporated in the data.
- Amazon should intentionally fix the bias by either pulling up the employment rate of females or using other roundabout ways $\implies$ attempt to minimize as much as possible
- ensure that algorithm does not lead to bias $\textemdash$ usually black-box and not disclosed to outsiders, then hard to identify the problems
#### Discussion: Racial Bias in Healthcare
In one of the US's healthcare system algorithms, they use **historical health costs** as a metric to profile patients.
- provide recommendations for doctors to make decisions $\implies$ algorithm's output could affect the doctor's decisions.
- for patients who spend more, they are likely to be healthier, it is an unfair algorithm.
- health cost is heavily dependent on one's spending power, but does not indicate the health needs of a patient.
- if there is no research term to investigate commercial algorithms, then it is hard to prevent harm from these algorithms.
	- companies designing these techniques do not have the intention to discriminate a particular group
	- however, due to various reasons like convenience and data availability, then the bias is inherently introduced.
#### Discussion: Meta AI-Driven Layoffs
26 Meta employees sued the company for allegedly using AI systems to select people to lay off.
- use **metrics** like keystore and activity-monitoring data, AI token-usage dashboards and algorithmically assisted performance rankings to determine who to lay off.
	- the metrics cannot be fulfilled by employee on medical or family leave or have some form of disability $\implies$ unable to hit the KPI.

- the employees are currently still employed in Meta, but may not remain soon after the decisions are done.
### 4. Stakeholder Interaction and Communication

#### General Disclosure

#### Option to Opt Out

##### Risk, Reversibility and Alternative Decision-Making Mechanisms

##### Costs, Parallel Systems and Technical Feasibility

#### Communication Channels

#### Acceptable User Policies (AUPs)

#### Discussion: HSBC AI Governance in Loan Applications

#### Global Model Oversight Committee (GMOC)

#### Model Risk Management (MRM) Framework

##### Roles, Training, Principles and Vendor Management

##### Standards and Auditability

#### Managing Loan Application Risks and Keeping Customers in the Loop

#### Discussion: Standard Chartered Responsible AI

#### FRIDAY Framework and Responsible AI Council

#### Five Main Engines

##### Explainable AI

##### Data Suitability

##### Robustness

##### Model Monitoring and Stability

##### Model Review and Validation

## Model AI Governance Framework for Generative AI

### Framework Overview: AI Verify

### 1. Accountability

### 2. Data

#### Trusted Use of Personal Data

#### Balancing Copyright with Data Accessibility

### 3. Trusted Development and Deployment

#### Development: Baseline Safety Practices

#### Disclosure: Transparency

#### Evaluation: Benchmarking and Red Teaming

### 4. Incident Reporting

### 5. Testing and Assurance

### 6. Security

### 7. Content Provenance

#### Digital Watermarking

#### Cryptographic Provenance

##### Coalition for Content Provenance and Authenticity (C2PA)

### 8. Safety and Alignment R&D

### 9. AI for Public Good

#### Discussion: Apple Reference Image

#### Discussion: Anthropic Alignment Group

## Model AI Governance Framework for Agentic AI

### Four Dimensions of Responsible Agentic AI Deployment

#### 1. Assess and Bound the Risks Upfront

#### 2. Make Humans Meaningfully Accountable

#### 3. Implement Technical Controls and Processes

#### 4. Enable End-User Responsibility

#### Discussion: Dayos Agentic AI Governance

#### Tiering and Bounding Agentic Actions by Risk Level

## MAS AI Governance

### FEAT Principles for AI and Data Analytics (AIDA)

#### Fairness

##### Justifiability

##### Accuracy and Bias

#### Ethics

#### Accountability

##### Internal Accountability

##### External Accountability

#### Transparency

### FEAT Principles Assessment Methodology

#### Four FEAT Areas and Fourteen Principles

#### Assessment Methodology Checklist: Appendix A

##### Step 0: Principles to Practice

##### Step 1: Define System Context and Design

##### Step 2: Prepare Input Data

##### Step 3: Build and Validate

##### Step 4: Deploy and Monitor

### MAS AI Risk Management: Good Practices

#### Oversight of AI Risk Management

#### Key AI Risk Management Systems, Policies and Procedures

#### AI Life Cycle Controls, Capabilities and Capacities

#### Discussion: Is Singapore's AI Governance Framework Sufficient and Appropriate?

