## Introduction to Data Governance
### Motivation
Previously, companies don't really consider data as an **asset** that **should be protected** and **well-governed**.
- leakage or mishandling of data can led to **reputational** and **financial** losses.
#### Importance of Data Governance
- Growing amount of data (~175 Zettabytes or $\sim 175 \times 2^{70}$ bytes by 2025)
- Growing number of people working with data
- methods of data collection advancing (i.e. real-time data collection)
- new types and sensitive data is being collected $\implies$use cases of data are increasingly (but we need to determine if these are all appropriate)
- new regulations and ethical concerns regarding data collection and usage
#### Data Security Incidents
There are many data-related incidents everyday around the world. Indicates that cybersecurity-related data governance is a issue that companies continuously need to solve.

1. **Singtel Optus Incident 2022** $\textemdash$ hit with class action lawsuit in 2022 after breach
	- telecommunications subsidiary in Australia of SingTel with wide market coverage
	- telecommunications service was down due to a cyber incident $\implies$ infrastructure will be **affected** (i.e. monitoring tools in hospitals) and the associated harm caused can be severe
	- in Singapore's context, this is a privately-owned CII.

2. **Centerpoint Energy**, a CII power firm in the US disclosed a data breach
	- US utility company based in Houston Texas that provides electric and natural gas services.
	- awaiting penalties from regulatory bodies.
	- if critical services are down (availability) or data has been breached (confidentiality), the impact on society is severe.
	- if in Singapore and we assume that Centerpoint is **not government-owned**, then both the PDPA and the cybersecurity act both apply to them..
#### Data Privacy Incidents
Relates to appropriate disclosure of data and privacy matters.
1. **Meta incident** $\textemdash$ Cambridge Analytica scandal
	- Meta did not fully disclose how data collected on the platform would be used (and sold to 3rd parties)
		- consumers assume that user privacy protection is strong on this platform
		- as long as consumers participate in one of their surveys, the 3rd party doing the survey will be able to recommend the survey to one's Facebook friends

	- Meta allowed Cambridge Analytica to access user's personal data $\implies$ intrusion of privacy
	- whistleblower highlighted this incident
		- eventually, settled legal action for the Cambridge Analytica data breach (i.e. agree to resolve case with stakeholders without judge/jury making decision)

2. **Sephora Incident** $\textemdash$ opting in/out from data sharing programs are not adhered to by the company
	- misleading customers, using fraudulent practices that *violate* data subject's rights.
### What exact should we govern?
In addition to **security** and **privacy** of data, we care about:
- ==**fair use of data:**== do organizations abuse or infringement of intellectual property in their activities utilizing the data.
<br>
- ==**data quality**== is how we can demonstrate that we have good data governance
	- *aspects include:* accuracy, authenticity/integrity, timeliness, relevance to business problems, consistency in terms of format and definitions, completeness of data
	- if data is tampered or modified in some way, we have to fix it
<br>
- ==**data ownership:**== accountability for the quality, security and appropriate use of data assigned 
	- how responsibilities are split?
	- engaging external data processors or use internal processing (handle by the company itself)?
	- these need to be *institutionalized and formalized* in policy, user training or system configurations to demonstrate a mature approach to data governance
	- poor data governance have inconsistent and ad-hoc ways to manage the data.
<br>
- ==**people**:== could be one source of collecting and using data
	- need to have policies to well-govern people collecting the data as well.
<br>
- ==**data collection:**== dealing with *data minimization principles*
	- do we only collect the data when it is **required for business purposes** $\implies$ being able to justify the data collection.
	- collecting data outside of necessity can be seen as:
		- dangerous $\textemdash$ higher risk of data leakage with more information that is collected.
		- unfair $\textemdash$ abuse the data subjects.

> [!fail] Sensitive data is not an attribute
> Based on the *sensitivity or classification level*, we can implement corresponding ways to protect it.
> - regardless of the classification, data governance **should still be applied**!
### Data Governance & Decision Domains
> [!note] Data Governance 
> **Data Governance** encompasses *technical, policy and regulatory frameworks* to **manage data** across its lifecycle, from creation to deletion and across different policy domains (i.e. health, research, public administration and finance).
#### Data lifecycle
**planning** (follow data minimization principles) $\rightarrow$ **collection** (data quality is guaranteed) $\rightarrow$ **processing** (reduce bias in building algorithms and software systems) $\rightarrow$ **usage** (appropriateness: security, privacy, fairness) $\rightarrow$ **disposal / archival**
#### OECD Framework for Data Governance
Has five interrelated decision domains.
![data-governance-domains|420](../assets/data-governance-domains.png)
#### Discussion: DBS Data Governance
Has three key principles to guide data management practices. They can reflect **security, privacy and fair usage** are emphasized across all their business domains.
##### 1. Keeping data safe and secure
- Relates to data protection.
- *Arrangement 1:* Enterprise Data Security Framework (EDSF) which covers security classification, risk management, security, as well as data ownership, responsibilities and accountability.
- *Arrangement 2:* At technical level, they have **Arculus**: next-gen in-house data policy engine
	- for more traditional systems, access is granted via roles
	- enables access to data at *a persona-level*, on a **more granular level** $\textemdash$ each individual users have their own profiles through the use of third party solutions to *enhance data security.*
		- involves profiling users via hardware ID, geolocation (access location), time of data access, low-level data action performed on the platform
		- profiling allows DBS to categorize people

	- provision of real-time anomaly detection, proactive support, self-healing and enhanced surveillance $\implies$ keep data safe and secure.
##### 2. Use data responsibly
- building trust through fair, ethical and responsible usage of data & AI (fairness to customers)

- *Arrangement 1:* Responsible Data Use (RDU) framework to ensure data use is ==**lawful**== (what can one collect), ==**ethical**== (is there abuse of consumers) and ==**fair**== (how one uses the data).
	- ethical and moral components are highly subjective and open to debate.
	- data can be handled by humans or can be delegated to automated software and AI (adopting a hybrid approach).
	- want to ensure that there are deliberate arrangement in handling and using data.
	- To ensure all teams follow the framework, there is a Responsible Data Use committee to deal with issues on a **structural level**.

- *Arrangement 2:* PURE framework
	- **Purposeful:** data serving valid business problem?
	- **Unsurprising:** following common sense, is the data activity is expected?
	- **Respectful**: to consumers and stakeholders
	- **Explainable**: are there justifiable data decisions made?

- *Arrangement 3:* AI Governance
	- use the same three principles of **data safety, responsible utilization and stringent privacy.**
	- have built two in-house solutions for unified data governance
		- Advancing DBS with AI (ADA) $\textemdash$ centralize data and ensure governance and data quality.
		- AI protocol and knowledge repository (ALAN)  $\textemdash$ accelerate AI tools creation and deployment

	![dbs-use-data-responsibly|550](../assets/dbs-use-data-responsibly.png)
##### 3. Upholding trust through our privacy posture 
- place privacy at the heart of product design and services.
- DBS has attain the Data Protection Trustmark certification from IMDA
- principles include: ensuring **transparency**, **respecting** stakeholder's **privacy**, **intentionally embedding** data protection impact assessments, adhering to **established data breach management processes** and regular **employee training**
##### Does DBS sell customer's data?
Although they **do not sell** personal data for financial gain, they can still from time to time *disclose personal data* to DBS personnel or 3rd parties, any time it is justifiable to do so.
- at privacy policy level, this is already disclosed to consumers.
- i.e. sharing data to cybersecurity vendors, insurance companies, credit card companies and other banks.
## GDPR
Provides the most comprehensive requirements in terms of **data protection**. To be used as a reference and common understanding of data governance.
- good example of a leading data protection law

> [!note] GDPR
>  **GDPR** is an EU law on data protection and privacy in the European Union and the European Economic Area

GDPR applies when we monitor EU citizens.
### Material Scope
All organizations holding and processing EU resident's personal data regardless of geographic location.
- if EU resident can use one's platform or application, then one needs to comply with GDPR
### Territorial Scope
Scope is not limited to the geographical territory of the EU
- setting of the territorial scope: depends on whether we need to monitor the behaviour of data subjects in the EU
### Rights of data subjects
EU cares quite a lot about various aspects of data privacy and security
- other countries data privacy regulations are usually a subset of that of the GDPR.

1. Information and access of personal data

2. Rectification & Erasure
	- if there is an error (data accuracy issue), then companies need to fix the error
	- data subjects have a right to erasure (i.e. to be forgotten) $\implies$ able to request deletion of personal information.
	- right to restriction of processing (i.e. cannot process using AI agents)
	- right to data portability

3. Right to object and automated individual decision-making
#### Discussion: Clearview AI
Purpose is to enable law enforcement to investigate crime and surveillance.
- facial recognition solutions which are used to identify individuals that are captured in photographs.
- access to 70 billion images
- trained on the most advanced dataset

Operate in the US and support law enforcement in the US
- don't have a branch in the EU, since it will be difficult for them to comply with GDPR
- does not serve the EU market
- their address is in New York (not physically in the EU)

Some EU residents were concerned that their personal photographs were included in Clearview's database.
- confirmed that their photos are in the database
- EU privacy watchdog (i.e. Dutch Data Protection Agency) imposed fines on Clearview for illegal data collection.
	- heavily violate data subject's rights

- GDPR still applies to them in this case as they process EU residents information.
	- Photos downloaded from the web are not only limited to persons outside of the EU (technically and economically impossible to do so).
	- When downloading information, they won't explicitly tell people that they are collecting their photos and seek their consent before doing so.
	- however, the company does not feel that they are subject to GDPR.
	- Clearview AI voluntarily responded to respondents initially, but they have terminated the practice of responding to EU residents.
		- photos are already in the database, so they obviously already violate subject's rights.

- continuous monitoring activities on social media platforms

Violate the lawfulness and unfairness principles
- don't respect data subjects because they are not informed
- violations include:
	- unlawful processing of personal (biometric) data
	- not fully inform citizens about processing
	- not responding to access requests by citizens (need to respond to queries)
	- not designating a representative in the EU
### Key Data Protection Principles
1. Lawfulness, fairness & Transparency
	- how to argue that data activities are lawful? we can use a set of criteria
		- consent provided
		- contract: contract between company and data subject
		- legal obligations: justification of purpose of collection (i.e. know your customer)
		- vital interests: needed to provide vital interest of the data subject or another person
		- public task: processing is necessary for a task in public interest (due to law enforcement's request), can also serve as a lawful base
		- legitimate interests: collection of data in banks to detect fraud, business analytics purposes
			- if one already gives consent and signs a contract, then this is already provided

2. Purpose limitation $\textemdash$ collect data for legitimate purposes that are explicitly specified only.

3. Data minimization

4. Accuracy

5. Storage Limitation

#### Discussion: Amazon surveillance of workers
French Data Protection Authority found that they violated several principles of the GDPR. They want to fine Amazon because they send a warning to Amazon that monitoring employees is unethical.

- **failure to comply with data minimization principles:** company does not need access to every detail of quality and productivity indicators.
	- company can be limited if agencies always argue that it violates data minimization.
	- very debatable, since granular data collection can be necessary to improve efficiency and managing the employees $\implies$ challenging to quantitatively evaluate this 

- **failure to ensure lawful data processing:**
	- stow machine gun indicator: if employee scans items too quickly
	- idle time: scanner downtime
	- latency under 10 minutes
	- Amazon has historical data and thus they have some background information on how the indicators can be meaningful in profiling workers.
		- from a regulator's POV, it may seem that it does not comprehensively indicate performance
		- costly to fight against the government, but it does not mean that they fully agree with the law.

- **failure to comply with obligation to provide information & transparency**
	- Amazon only informed employees in the warehouse, while temporary workers were not properly informed

- **failure to comply with obligation to ensure security of personal data**
	- weak passwords and shared accounts

On paper, rights seem easy to implement, but this is hard in practice.

### Representative
If deemed to be a data controller, then need to assign a representative.
- since they have no person in the EU, then we cannot effectively implement and enforce the GDPR on Clearview AI.
- how to effectively have cross jurisdiction.

#### Discussion: TraceTogether token
Recording of movement to more effectively manage contact tracing efforts.
- TT data used by law enforcement for criminal investigations.

Violation of the purpose limitation principle of the GDPR
- data is only used for public health issues, without recollecting consent for other purposes such as criminal tracking and criminal investigations.
- not very lawful to a certain extent even though it may be for a "public task" reason.
	- if said outright that it is used for criminal tracking, the effectiveness of this will be decreased (i.e. data can be manipulated)

We should try to uphold consent, but in reality it is a dilemma.
- culture and norm in Europe is different.
- in China, there won't be a fuss as they know that the govt prioritize public safety over individual privacy rights.

#### Discussion: GoJek
Criteria: They do not need to continuously monitor EU citizens as part of their business.
- GDPR does not apply to them as the business nature is different.
- does not matter if they do business or are located in the EU.

## Local Data Governance Examples & Guidelines

### Data Protection Trustmark Certification