## Introduction to Data Governance
### Motivation
Previously, companies don't really consider data as an asset that should be protected.
- whereas not, it is important
- leakage of data can led to reputational and financial losses

#### Data Security Incidents
1. Singtel Optus Incident 2022 $\textemdash$ Optus hit with class action lawsuit in 2022
	- telecommunications subsidiary in Australia with wide market coverage
	- telecomms service was down due to an incident $\implies$ infrastructure will also be affected (i.e. monitoring tools in hospitals) and the harm caused can be severe

2. Centrepoint Energy, a CII firm in the US disclosed a data breach
	- awaiting penalties from regulatory bodies
	- if critical services are down (availability) or data has been breached (confidentiality), this would be severe
	- if in Singapore, if we assume that it is not government-owned, then both the PDPA and the cybersecurity act both apply to them.

#### Data Privacy Incidents
Relates to disclosure of data and privacy matters
1. Meta incident $\textemdash$ Cambridge Analytica scandal
	- did not fully disclose how data collected on the platform would be used (and sold)
	- Meta allowed Cambridge Analytica to access user's personal data $\implies$ intrusion of privacy
	- whistleblower highlighted this incident

2. Sephora Incident $\textemdash$ opting in/out from data sharing programs are not adhered to
	- misleading of customer, fraudulent practices that violate data subject's rights.

### What exact should we govern?
In addition to security and privacy, we care about:
- **fair use of data:** abuse or infringement of intellectual property
- **data quality** (is how we can demonstrate that we have good data governance) $\implies$ accuracy, authenticity/integrity, timeliness and relevance for business problems, consistency in format, completeness of data
	- if data is tampered or modified in some way, we have to fix it

- **data ownership:** how the responsibilities are split
	- engaging external data processors or use internal processing
	- these need to be institutionalized and formalized in policy, training or system configurations

- **people**: could be a source of collecting the data
	- need to have policies to well-govern them

- **data collection:** *data minimization principles*
	- do we only collect the data when it is needed for business purposes $\implies$ being able to justify this is a good business practice
	- collecting data outside of necessity can be unfair $\textemdash$ abuse the data subjects.

If we come with some ways to repair data, it will be adhoc.

### Data Governance & Decision Domains
Data lifecycle:
- planning (follow data minimization principles) $\rightarrow$ collection (data quality) $\rightarrow$ process $\rightarrow$ usage (appropriate: security, privacy, fairness) $\rightarrow$ disposal / archival
#### Discussion: DBS Data Governance
Has some key principles to guide the data practice. They can reflect some key dimensions $\textemdash$ security, privacy and fair usage
1. ==Keeping data safe and secure:== data protection
	- Enterprise Data Security Framework which covers security classification, risk management, security, ownership and accountability
	- At technical level, they have **Arculus**: next-gen in-house data policy engine
		- enables access to data at *a persona-level*, on a more granular level $\textemdash$ each individual users have their own profiles through the use of third party solutions
		- provision of real-time anomaly detection, proactive support and enhanced surveillance.
		- i.e. hardware ID, geolocation, time of data access, data action performed (i.e. massive data download?)

2. ==Use data responsibly:== building trust through fair, ethical and responsible usage of data & AI (fairness to customers)
	- Responsible Data Use framework to ensure data use is **lawful** (what can one collect), **ethical** (abuse of consumers, is more subjective) and **fair** (how one uses the data).
		- data can be handled by humans alone or can be delegated to automated software and AI

	- PURE framework
		- Purposeful: valid business problem?
		- Unsurprising: when following common sense, the data activity is expected?
		- Respectful: to consumers and stakeholders
		- Explainable: justifiable data decisions?

	- To ensure all teams follow the framework, there is a Responsible Data Use committee to deal with issues (structural level)

	- AI Governance Principles $\textemdash$ data safety, responsible usage and stringent privacy

	- always uphold trust through privacy posture.

	- although they do not sell personal data for financial gain, they can still from time to time disclose personal data to DBS personnel or 3rd parties, any time they think it is reasonable to do so.
		- i.e. between DBS and other banks or insurance companies.

3. ==Upholding trust through our privacy posture:== place privacy at the heart of product design and services.
## GDPR
Provides the most in terms of data protection. To be used as a reference and common understanding of data governance.
- good example of a data protection law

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