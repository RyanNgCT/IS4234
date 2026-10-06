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
Relates to data protection.
- *Arrangement 1:* Enterprise Data Security Framework (EDSF) which covers security classification, risk management, security, as well as data ownership, responsibilities and accountability.
<br>
- *Arrangement 2:* At technical level, they have **Arculus**: next-gen in-house data policy engine
	- for more traditional systems, access is granted via roles
	- enables access to data at *a persona-level*, on a **more granular level** $\textemdash$ each individual users have their own profiles through the use of third party solutions to *enhance data security.*
		- involves profiling users via hardware ID, geolocation (access location), time of data access, low-level data action performed on the platform
		- profiling allows DBS to categorize people

	- provision of real-time anomaly detection, proactive support, self-healing and enhanced surveillance $\implies$ keep data safe and secure.
##### 2. Use data responsibly
- building trust through fair, ethical and responsible usage of data & AI (fairness to customers)

- *Arrangement 1:* **Responsible Data Use (RDU)** framework to ensure data use is ==**lawful**== (what can one collect), ==**ethical**== (is there abuse of consumers) and ==**fair**== (how one uses the data).
	- ethical and moral components are highly subjective and open to debate.
	- data can be handled by humans or can be delegated to automated software and AI (adopting a hybrid approach).
	- want to ensure that there are deliberate arrangement in handling and using data.
	- To ensure all teams follow the framework, there is a Responsible Data Use committee to deal with issues on a **structural level**.
<br>
- *Arrangement 2:* **PURE framework**
	- **Purposeful:** data serving valid business problem?
	- **Unsurprising:** following common sense, is the data activity is expected?
	- **Respectful**: to consumers and stakeholders
	- **Explainable**: are there justifiable data decisions made?
<br>
- *Arrangement 3:* **AI Governance Framework**
	- use the same three principles of **data safety, responsible utilization and stringent privacy.**
	- have built two in-house solutions for unified data governance
		- Advancing DBS with AI (ADA) $\textemdash$ centralize data and ensure governance and data quality.
		- AI protocol and knowledge repository (ALAN)  $\textemdash$ accelerate AI tools creation and deployment

	![dbs-use-data-responsibly|510](../assets/dbs-use-data-responsibly.png)
##### 3. Upholding trust through our privacy posture 
- place privacy at the heart of product design and services.
- DBS has attain the Data Protection Trustmark certification from IMDA
- principles include: ensuring **transparency**, **respecting** stakeholder's **privacy**, **intentionally embedding** data protection impact assessments, adhering to **established data breach management processes** and regular **employee training**
##### Does DBS sell customer's data?
Although they **do not sell** personal data for financial gain, they can still from time to time *disclose personal data* to DBS personnel or 3rd parties, any time it is **justifiable** to do so.
- at a privacy policy level, this is already disclosed to consumers.
- i.e. sharing data to cybersecurity vendors, insurance companies, credit card companies and other banks.
## GDPR
Provides the most comprehensive requirements in terms of **data protection**. To be used as a reference and common understanding of data governance.
- good example of a leading data protection law
- effective since May 2018

> [!note] GDPR
>  **GDPR** is an EU law on data protection and privacy in the *European Union* and the *European Economic Area*.

GDPR applies when **organizations monitor EU citizens**.
- does not matter if company does business in the EU
- does not matter if company was not the one performing data collection (i.e. buying or sharing EU personal data from other parties)
### Material Scope
All organizations holding and processing EU resident's personal data *regardless of geographic location*.
- if EU resident can use one's platform or application, then one needs to comply with GDPR

> [!error] GDPR does not apply to
> 1. activity outside the scope of law
> 2. member states when carrying out activities within scope of the Treaty of the EU
> 3. **purely personal or household activities** (with no professional/corporate connection)
> 	- i.e. accidentally leaking EU friend's details in misconfigured Google Sheets will not result in liabilities.
> 4. competent authorities for **investigation, detection and prosecution** of criminal offenses or **enforcement** of criminal penalties.
### Territorial Scope
Scope is **not limited** to the geographical territory of the EU, also applicable to processing by controllers outside of the EU.
- setting of the territorial scope: depends on whether we **monitor the behaviour of data subjects** in the EU
- i.e. natural persons tracked on internet, with *potential subsequent use* for
	- profiling the data subjects
	- take decisions concerning the data subject
	- predicting data subject's preferences, behaviours and attitudes
### Rights of data subjects
EU cares quite a lot about various aspects of data privacy and security
- other countries data privacy regulations are usually a subset of that of the GDPR.
#### 1. Information and access of personal data
- right to be informed
- right of access: 
	- can obtain confirmation of processing of personal data
	- if personal data is processed, subject can ask for said data
#### 2. Rectification & Erasure
- if there is an **error** (data accuracy issue), then companies need to **fix the errors** in the data
- data subjects have a right to **erasure /deletion** (i.e. right to be forgotten) $\implies$ able to request deletion of personal information if not using services of organization.
	- companies have to respond to data subject's request and make sure that they have proof of data deletion when requested.
- right to **restriction of processing** (i.e. cannot process data, whether using human or AI methods)
- right to **data portability**
#### 3. Right to object and automated individual decision-making
- right to object
- right to avoid automated individual decision making (inclu. profiling)
#### Discussion: Clearview AI
Purpose is to **enable law enforcement** to investigate crime and conduct surveillance on citizens.
- facial recognition solutions which are used to identify individuals that are captured in photographs.
- access to 70 billion images
- trained on the most advanced dataset
$$
\begin{align}
\\
\end{align}
$$

Operate in the US and US support law enforcement
- **don't have a branch in the EU**, since it will be difficult for them to comply with GDPR
- does not serve the EU market
- their address is in New York (not physically in the EU)

Some EU residents were concerned that their personal photographs were included in Clearview's database.
- Clearview AI confirmed that their photos are in the database.
- EU privacy watchdog (i.e. Dutch Data Protection Agency) *imposed fines on Clearview* for illegal data collection.
	- heavily violate data subject's rights
##### GDPR Applicability to Clearview AI
GDPR still applies to them in this case as they process EU residents information.
- Photos downloaded from the web are **not only limited** to persons outside of the EU (technically and economically impossible to do so).
- Clearview does not reach out the data subjects for consent before downloading their photos $\implies$ **right to be informed** is **violated**.
- practice the *continuous monitoring* of data subjects on social media platforms
##### Clearview's POV
The company does not feel that they are subject to GDPR.
- during the time where Clearview is growing, they did not have SOPs for answering of queries.

Clearview AI voluntarily responded to respondents initially, but they have terminated the practice of responding to EU residents.
- company is still responsible for answering EU residents.
- photos of subjects are still included in the database, so they obviously already violate subject's rights.

Poor excuse provided by Clearview to not comply with GDPR.
##### Further Discussion: Clearview AI violations of GDPR lawful bases
Violates the **lawfulness and unfairness principles** (see below). These include the following categories:
- not fully informing users about processing
	- not lawful and is unfair, because consent was not given for collecting personal and biometric data
	- not transparent, as the data was collected secretly.

- not responding to access requests by citizens 
	- need to respond to queries and cannot just avoid them

- not designating a representative in the EU
### Key Data Protection Principles
#### 1. Lawfulness, Fairness & Transparency
How to *interpret or argue* that data activities are lawful? $\textemdash$  this could be more ambiguous

> [!example] Criteria for evaluating lawfulness
> **At least one** of the six lawful bases for processing as below <u>**must**</u> apply.
> - **consent**: provided by data subjects?
> - **contract**: contract between company and data subject regarding data collection, processing and archival
> - **legal obligations:** justification of *purpose of collection* (i.e. know your customer practices in customer requires orgs to request for personal information and collect photographs etc.)
> - **vital interests:** needed to *protect the interests* of the data subject or another person
> 	- i.e. hospital collecting sensitive bio-data for medical treatments. 
> - **public task:** processing is necessary for a *task in public interest* (due to law enforcement's or official request etc.)
> - **legitimate interests:** collection of data in banks to detect fraud, business analytics purposes
> 	- if one already gives consent and signs a contract, then this is already provided
> 	- i.e. for DBS collects transaction data and other data related for business intelligence (fraud detection, prediction etc.)

$$
\begin{align}
\\\\
\end{align}
$$
> [!warning] Remark
> - Legitimacy and importance or vitality of interest are **subjective** and up for debate. 
> - Need to ensure the designs are reasonable.
#### 2. Purpose limitation 
Collect and process data for **legitimate purposes** that are explicitly specified to data subject, cannot use for others not agreed upon.
#### 3. Data minimization
Only collect and process as much data as is **absolutely necessary** for the purposes specified.
#### 4. Accuracy
Organizations must keep data **up-to-date and accurate**.
#### 5. Storage Limitation
Organizations can only store PII data for as long as necessary for the specified purpose.
#### 6. Confidentiality & Integrity
Processing must be done in ways to ensure appropriate or reasonable security (i.e. CIA, with C using encryption).
#### 7. Accountability
Data controller responsible for being able to demonstrate GDPR compliance with all the above principles.
#### Discussion (for Point 1): Amazon surveillance of workers
Data collection relating to worker's productivity, correlated with movements of the hand-held devices.
- move too fast or stays still for more than 10 minutes: red flags for productivity (to profile employees)
- will affect employee's appraisal, evaluation, bonuses and contract renewal

French Data Protection Authority (CNIL) found that they **violated several principles of the GDPR**. Amazon was fined $\texteuro 27$ million to send a warning to Amazon that *monitoring employees* is **unethical**.
- used sort of a "detour method" to get their warning across to Amazon.
##### 1. Failure to comply with data minimization principles (GDPR Art. 5.1.c)
- according to CNIL, Amazon does not require access to every detail of employee's quality and productivity indicators.
	- such indicators used to "provide assistance" to employees or reassign them.
	- can still use more traditional ways to monitor their productivity.
	- nowadays companies profile or use sensors on employees on more of an individual level.
- innovation of companies can be *severely restricted* if enforcement bodies argue that it violates data minimization.
- **very debatable**, as granular data collection can be **necessary** to improve efficiency and better manage the employees
	- challenging to *quantitatively evaluate* the rights of employees and the employer
	- sometimes, it relies on committee's personal judgements.
##### 2. Failure to ensure lawful data processing
CNIL restricted committee consider three indicators used by the company to be illegal. Amazon use these three **biased (and siloed) indicators** to evaluate warehouse employee performances.
- *stow machine gun indicator* $\textemdash$ signals an error when employee scans items too quickly, $\lt 1.25$s from previous item $\implies$ employee is doing things haphazardly
- *idle time indicator $\textemdash$* scanner downtime of $\ge 10$ minutes $\implies$ indicates employee is not doing their work
- *latency under 10 minutes indicator* $\textemdash$ signal periods off scanning between 1 and 10 minutes

<br>

Amazon may have historical data of their employees and thus they have some background information on how **indicators** can be **meaningful and relevant** in profiling workers.
- from a regulator's POV, it does not comprehensively indicate employee performance
- *costly to fight* against the government, but it does not mean that the company being charged fully agrees with the law.
- interpretation of "lawful" is very ambiguous and unclear.
##### 3. Failure to comply with obligation to provide information & transparency
- Amazon only informed employees **in the warehouse**, while temporary workers and external workers were not properly informed about data collection $\implies$ right to be informed
- violation of consent rights of data subjects (should inform everyone)
##### 4. Failure to comply with obligation to ensure security of personal data
- Poor Security Arrangements that does not reflect due diligence: use of weak passwords and shared accounts

On paper, GDPR rights seem easy to implement, but this is hard in practice.
### GDPR Representative
If deemed to be a **data controller**, then need to assign a **representative** (per GDPR Art. 27).
- representative is a person in the EU who is designated by the company that represents then w.r.t. obligations under GDPR.
	- personal data is processed in relation data subjects for $\textemdash$ provision of goods and services or monitoring them.
#### Challenges in Cross-Jurisdiction Rulings
- since Clearview AI has no person in the EU, then we *cannot effectively implement* and enforce GDPR on the company
#### Discussion: Applying GDPR to TraceTogether token
Recording of movement to more effectively manage contact tracing efforts in Singapore.
- TT data used by law enforcement for criminal investigations $\implies$ result in trust issues among the public.
- this is considered as a *public incident* that the government needs to carefully manage.
###### Violation of GDPR Purpose Limitation
- data is only used for public health issues, without re-collecting consent for **other purposes** such as *criminal activity tracking and investigations*.
- we can argue that this repurposing is **not very lawful** to a certain extent even though it may be a *"public task"*.
	- consent and contracts are important at the point of collecting the data.
	- if said outright that movement data is used for criminal tracking, then the **effectiveness will be decreased** (i.e. data can be manipulated)
	- need to consider trade-offs between public safety and citizen's rights.

- at a legal level, possible to include this purpose in the fine print, but this brings about new ethical concerns as well.
###### Best practice approach
We should try to uphold consent as much as possible.
- culture and norm in Europe is different (can become a more severe public event).
- in China, there won't be a fuss about this as they know that the govt prioritizes public safety over individual privacy rights.
#### Discussion: GoJek.SG
Local ride hailing business in Singapore. GDPR does **not** apply to them.

Criteria: They **do not need** to **continuously monitor EU citizens** as part of their business.
- GDPR *does not apply to them* as the business nature is different.
- there may be some EU citizens using GoJek's service in Singapore temporarily.
- does not matter if they do business or are located in the EU.
$$
\begin{align}
\\\\\\
\end{align}
$$
### Synthetic Data
> [!note] Synthetic Data
> **Synthetic Data** is a new privacy engineering technique that creates a "synthetic twin" of a real dataset, replacing all personal information with artificial values, while *preserving* key statitical properties.

Can either be fully or partially synthetic (with inclusion of artificially generated data points).

## Local Data Governance Examples & Guidelines

### Data Protection Trustmark Certification (DPTM)
> [!note] Data Protection Trustmark 
> **Data Protection Trustmark** is a voluntary enterprise-wide certification validating data protection practices. It certifies organizations who have robust data protection practices to ensure citizen's personal data are adequately safeguarded.
> - developed by PDPC and IMDA
#### Properties
 - allows orgs to demonstrate compliance with PDPA and IM8 Personal Data Protection Policies & Standards.
 - orgs with ISO/IEC 27001 (Infosec Management) and 27701 (PIMS) may find it easier to attain the DPTM $\implies$ shares some form of alignment

#### Checklist
1. Governance and Transparency
	- roles and responsibilities
	- establishment of data protection policies and practices
	- monitoring compliance & review of policies and practices
	- processes for handling queries, complaints and special requests
	- identification, assessment and addressing data protection risks
	- managing data breaches
	- accountability
	- internal communication and training

2. Management of Personal Data
	- determining appropriate purpose
	- appropriate notification, consent, use, disclosure
	- exceptions that can be made
	- overseas transfer

3. Care of Personal Data
	- appropriate protection, retention, disposal
	- working with third parties
	- accuracy and completeness

4. Safeguarding Individual Rights
	- withdrawal of consent
	- access rights
	- provisions for corrections
#### Discussion: NUS Data Governance Model
Three levels hierarchy
- Data Governance and Management Steering Committee
- Data Governance Team (Stakeholders from NUS IT, Compliance and other Data Governance Teams)
- Business (Data Stewards, Data Manager Leads/Managers) and IT (Data Custodians)

$$
\begin{align}
\\\\
\end{align}
$$
#### Discussion: NUS Data Management
Refer to NUS Data Management Policy. Has six principles:
- shared responsibility
- confidentiality (data classification)
- single source of truth (collection and storage)
- need to know
- need to keep (retention and disposal)
- security (data protection)
#### Discussion: IBM Data Governance
![IBM-data-governance-models|650](../assets/IBM-data-governance-models.png)

Data Governance Maturity model is a useful way to measure the effectiveness of org's data governance efforts
- areas of weaknesses (i.e. lower maturity) are identified and then remediated.


