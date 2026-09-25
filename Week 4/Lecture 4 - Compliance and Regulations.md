## Compliance & Regulation Dimensions
Guidance are just recommendations, whereas regulations often come with legal consequences.
### Terminology

| Term                  | Meaning                                                                                                                          | is Legally Binding?            | Example                                                |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ------------------------------------------------------ |
| Law                   | more general broad umbrella covering legally enforceable rules                                                                   | Yes (depends on source)        | Singapore Healthcare Law                               |
| Bill                  | proposed legislation introduced in parliament *before* it is passed and enacted                                                  | No                             | Health Information Bill                                |
| Act                   | legislation enacted by parliament<br><br>regulation dealing with **some specific issue**                                         | Yes                            | Health Products Act 2007<br><br>Cybersecurity Act 2018 |
| Regulation            | **extension of the law**: detailed subsidiary legislation made using powers of an Act                                            | Yes                            | Health Products (Medical Devices) Regulations 2010     |
| Directive / Direction | requirements or instructions issued by an authority, using powers granted by legislation<br><br>often used more in the EU region | Depends                        | Statutory direction issued by regulator                |
| Guideline / Guidance  | regulator's explanation of regulatory expectations and interpretation or recommended practices                                   | Usually not binding by itself. | HSA medical-device guidance                            |
### Core Regulatory Compliance domains
> [!example] Core Domains (non-exhaustive)
> 
> 1. **Information & Technology** $\textemdash$ dealing with data and informational hazards
> 	- data privacy, cybersecurity, operational resilience, AI governance
> <br>
> 2. **Customers & markets** $\textemdash$ focus on treating those that they label as customers fairly
> 	- aspects include consumer protection, fair dealing, product safety and competition
> 	- i.e. SingPost falsifying delivery records is abusing consumers and violated fair dealing/trading portion
> <br>
> 3. **Corporate Integrity** $\textemdash$ make sure organization follows the "correct" and ethical way. 
> 	- Anti-bribery, (avoiding) financial crime, sanctions, proper bookkeeping and financial records.
> 	- i.e. FTX case: violated integrity-related laws, no proper documentation of financial records and lack of transparency into operations of the business
> <br>
> 4. **People and society**
> <br>
> 5. **Environmental and sectorial rules** $\textemdash$ relating to ESG
> 	- environmental compliance, trade controls, licensing
> 	- sectoral / industry-specific requirements
#### Example: Singapore
Uses a combination of cross-sector statutes $+$ sectoral regulations
- **Information & Technology:**
	- Data and AI $\textemdash$ PDPA 2012, Model AI Governance Framework (non-binding, voluntary)
	- Cybersecurity $\textemdash$ Cybersecurity Act 2018, CCoP for CII

- **Consumers & Markets:**
	- Consumer Protection (Fair Trading) Act 2003, Competition Act 2004

- **Financial Services:**
	- Security & Futures Act 2001, Payment Services Act 2019, MAS Notices and Guidelines (mixture of binding and non-binding)

- **Healthcare:**
	- Healthcare Services Act 2020, Health Products Act 2007, Health Information Act 2026

- **Public Sector:**
	- Public Sector (Governance) Act 2018, Government Instruction Manual on ICT&SS Management (IM8; internal government instruction)

#### Example: US
Has overlapping federal, state and sector rules. 
- Federal laws are consistently applied to all states.
- State laws are more specific and localised in nature and approach issues in different ways.

- **Information & Technology:**
    - Data and AI — no single comprehensive federal privacy statute; HIPAA, GLBA, Children's Online Privacy Protection Act (COPPA), state privacy laws, NIST AI RMF (voluntary)
    - Cybersecurity — NIST Cybersecurity Framework 2.0 (voluntary), sector-specific requirements and state breach-notification laws
    - Telemedicine and Telematics $\textemdash$ some states may allow the collection of such data, while some prohibit the collection of use of such data (i.e. invasion of privacy)

- **Consumers & Markets:**
    - Federal Trade Commission Act, Section 5, Sherman Act, Clayton Act, state consumer-protection laws

- **Financial Services:**
    - Securities Act 1933, Securities Exchange Act 1934, Bank Secrecy Act, Dodd–Frank Act, agency and state rules

- **Healthcare:**
    - HIPAA and HITECH Act, Federal Food, Drug, and Cosmetic Act, FDA medical-device regulation

- **Public Sector:**
    - Federal Information Security Modernization Act 2014, FedRAMP, NIST SP 800-53

#### Example: European Union
Uses a combination of EU-wide regulations and directives $+$ national implementation and enforcement

- **Information & Technology:**
    - Data and AI — General Data Protection Regulation (GDPR), EU Artificial Intelligence Act (phased application)
	    - need to think about whether the AI law makes sense to be implemented or what are the flaws in these?

    - Cybersecurity — NIS2 Directive, EU Cybersecurity Act, Cyber Resilience Act, sector-specific requirements

- **Consumers & Markets:**
    - Unfair Commercial Practices Directive, Consumer Rights Directive, Digital Services Act

- **Financial Services:**
    - MiFID II / MiFIR $\cdot$ MICA (Markets in Crypto-Assets) Regulation, Digital Operational Resilience Act (DORA), EU anti-money-laundering (AML) framework

- **Healthcare:**
    - Medical Devices Regulation (MDR), In Vitro Diagnostic Medical Devices Regulation (IVDR), European Health Data Space Regulation; health service rules remain largely national

- **Public Sector:**
    - Interoperable Europe Act, Open Data Directive, EU-institution and Member State public-sector requirements
### Regulation Approaches
Different approaches each have their *pros and cons* from different perspectives, we may favour one over another.
- at a regulator level, it is hard to balance all three types and satisfy everyone.
- all boils down to the domain that we are regulating.

Many laws and regulations take on a mixed or hybrid approach.
- different parts are rule and principle-based.
- other parts may be more outcome-based.
$$
\begin{align}
\\\\\\
\end{align}
$$
##### 1. Rules-based
Specifies clear guidance and information what organizations must or must not do. Is **specific** and **quantifiable** in nature.
- not so much room for self interpretation, so may inhibit innovation more.

- i.e. Cybersecurity Code of Practice 2026 derived from Cybersecurity Act $\textemdash$ "CIIO shall review the list of approved applications at least once every 12 months"
	- specific rule-based requirements which are measurable.

> [!success] Advantages of Rules-based
> - Regulations are clear, straightforward and to a certain extent "easy to follow".
> - Clear regulations in heavily-regulated environments may be better.

> [!fail] Disadvantages of Rules-based
> - can be hard to come up with regulation for emerging domains and have it keep pace with the technology.
##### Discussion: Regulating AI in the EU
For the EU AI Act, it is tangible and quantity-based, but in reality it may not make sense in reality.

Based on the model's computing power and cost.
- models with higher power and cost requirements that hit a certain threshold are deemed to be "dangerous".

##### 2. Principle-based
Establishes **broad-based standards** of responsible conduct, but still provides the **general principles** to follow.
- from a business operation perspective, it is **easier and cheaper** to have this approach from a *compliance and auditing* perspective.
	- requirements for auditing and compliance would be lower as compared with a sole rule-based approach.

- i.e. *Singapore Code of Corporate Governance, 2023*
	- Principle 1: company is headed by an *effective* Board... (up to us to justify, open to debate)
	- Principle 2: board has appropriate level of independence, diversity of thought and background...

> [!success] Advantages of Principle-based
> - more adaptable, more flexible to certain circumstances.
> - give room for interpretation and customization, which some companies may value.
##### 3. Outcome-based
**Defines the result** that regulated firms **must achieve**.
- i.e. *UK Financial Conduct Authority's (FCA) Consumer Duty* $\textemdash$ asks the question do you fairly treat and deal with your consumers?
	- Have to just meet the outcomes in terms of: 
		- (a) products and services should offer fair value to the consumers
		- (b) fair price and value for consumers
		- (c) consumer understanding of information given to make timely and informed decisions
		- (d) adequate amount of support to meet consumer's needs

> [!success] Advantage of Outcome-based
> - give a lot of room for practitioners to design based on their context and practice.
$$
\begin{align}
\\\\\\\\\\
\end{align}
$$
## Compliance & Regulation Challenges
### Regulatory Environment
#### 1. Regulatory lags and gaps
With new technologies like AI, there will always be lags and policy vacuums in the regulations.
- regulations often arise as a result of the the **misuse of such new technologies**.
- i.e. Cryptocurrency in Japan: no way to regulate it properly and guarantee its legitimacy.
#### 2. Unavoidable Regulatory Ambiguity
From the regulations, there will arise ambiguity, which may result in:
- ✅ greater flexibility and customizations
- ❌ wrong interpretations, since no regulations being unclear can result in non-compliance
##### Example: PDPA Protection Obligation
- *"reasonable security arrangements"* to prevent unauthorized access, collection, use disclosure, modification, disposal or similar risks $\textemdash$ how do we interpret this? To some extent this is very vague.
	- every company can interpret in a different way. Each of them has different resources and operational environments (context) $\implies$ result in them coming up with their own interpretations
	- some companies and practitioners will be ok will it because they think that they can "defend themselves" in court in an event of a security incident.
	- the fault for this lies in the regulator's side.
	- from a regulator's POV, **being specific** or having an exhaustive list of possibilities can be **challenging** $\textemdash$ some companies may have challenges / may not have the bandwidth in meeting more specific requirements
#### 3. Arising cross-border inconsistency & coordination challenges
Coordination between different jurisdictions may be a challenge for globalized companies operating in many countries and environments.
- companies in this situation **will need to adapt and customize their GRC** for different markets, which can be quite challenging.
- **lack of coordination** and **information sharing** can lead to *financial crimes*.
- serves as a constraint on the regulator on international banks.
- it is with high doubt that this can be solved using technology.
##### Discussion: UBS Swiss Bank secrecy dispute
- Switzerland protects client information from unauthorized disclosures (preservation of confidentiality and national legal sovereignty). UBS in this case only needs to disclose information through permitted procedures.

- US wants to identify US taxpayers / citizens holding *undeclared foreign accounts* to prevent wealthy individuals from hiding their wealth and evade taxes.
	- requires some form of cross-border coordination across jurisdictions to accomplish this.

- UBS bank eventually have into US's demands since it operates out of the US as well and needs to comply with Internal Revenue service summons and reporting requirements.
	- "only because they are in the US" then the Swiss bank has to give in.
#### 4. Limited supervisory visibility and reactive enforcement
Enforcement of law is typically **reactive in nature** due to the **lack of bandwidth from regulators** / enforcement side.
- not possible to fully check compliance with legislations $\implies$ what seems feasible at policy level may not always be enforceable and administered (relates to bandwidth issues).
- regulators are also organizations with limited resources, which weaken the power of some regulations that require enforcement.
- supervisory technology is not really put into practice in reality, even though it may be marketed to solve such problems.
##### Discussion: Sephora Data Incident, 2024
Through the CCPA, consumers should be able to opt out of data collection by default (via the website).
- customers can choose to opt out for selling of data with 3rd parties, but that does not actually happen, as the data is sold **regardless of whether** customer has opted out.
- in reality, regulators often will not follow up unless that there are complaints or whistle-blowers.
- California governor found this through a "one-off" audit of large retailers.

### Organizational Challenges
#### 1. Minimum-compliance mindset & conflicting incentives
Organizations are ultimately business driven and need to compete in the market.
- speed, efficiency and time to market is very important to for-profit companies.
- regulatory requirements **serve as a barrier** to achieve the above and slows down the process $\implies$ not welcoming of regulations

- unless leaders fully embrace the merits of compliance and strongly believe to complying to requirements (this is very unlikely)
#### 2. Resource constraints
Risk Management, Compliance, Auditing and front-line workers have limited resources.
- compliance becomes sort of a burden for them
#### 3. Siloed ownership & disconnected controls
Another challenge at the organizational level.
- different departments only care about compliance related to their business function $\implies$ risk ownership is siloed and may lead to disconnected controls.
- whole organization does not have a standardized way to handle compliance issues.
	- siloed work: standardization of policies and compliance with policies is an issue, can cause problems for risk professionals (difficult to adjust structural issues).
#### 4. Third-party and supply-chain exposure
It is common to engage third party vendors, suppliers, collaborators from supply chain.
- some data and system assets will be exposed because of this
- how 3rd party performs also bring inevitable risk to one's business, that is hard to control.
	- controls can be weak (because it is external)

- Good to decrease outsourcing work as much as possible $\textemdash$ have more fine-grained control, increase visibility of work.
	- some companies are comfortable with this because they have the capability and (human and monetary) resources to do so.
	- converting outsourcing to insourcing may not be always good because not all companies can do this.
### Technology & Evolving Analytical Approaches
Constraints arising from a technology level.
#### 1. Fragmented systems and data
Common problem in enterprises because data is everywhere, no consolidation.
- solution is to create a single source of truth
#### 2. Legacy systems & manual processes
Another typical problem.
- i.e. banks are still using legacy systems like Excel and pivot tables to process transactions
- auditing visibility of this is low $\implies$ trouble aligning with regulatory requirements and comply with the necessary.

Some banks don't even have systems to record and archive important transactions.
- poor mindset in terms of governing assets.
#### 3. Outdated analytical approaches
Utilization and understanding of technologies keep improving.
- outdated approaches can limit ability to comply with requirements.
$$
\begin{align}
\\\\
\end{align}
$$
##### Example: individual / transaction-based analysis vs network based analysis.
- checking or auditing in banks used to be done individually, which can be sort of ineffective at times.
- However, banking activities and transactions is a network that involves multiple entities, so we require network-based analysis to detect fraud or financial crimes.
	- already adopted by card networks like VISA and MasterCard since they process large amounts of data as well.
	- for the rest of financial institutions, it is not widely adopted.
#### Discussion: MAS COSMIC Platform, 2024
First *centralized digital platform* to **facilitate sharing of customer information** among financial institutions to **combat** money laundering, terrorism financing and proliferation financing globally.
- *co-developed* by the regulator MAS and 6 major commercial banks in Singapore.
	- DBS, OCBC, UOB, Citibank, HSBC and StanChart Bank

- COSMIC participant FI may share customer information with another FI if said customer's profile or behaviour **displays red flags** (objectively-defined indicators).
	- defining red flags depends on the FIs themselves.
	- confidentiality of customers may be violated in this case.

- voluntary-based, but likely to be scaled up to include other financial institutions
	- they may possibly target smaller banks, insurance companies and crypto-currency exchange platforms to expand the network in future.

- Focused on financial crime risks: misuse of legal persons, misuse of trade finance of illicit purposes and proliferation financing (i.e. financing weapons of mass destruction).
## Local Compliance & Regulations
Different regulations exist due to the sector that one is operating in.
### Data Privacy: PDPA 2012
PDPA deals with data governance.

> [!tip] Personal Data Protection Act
> The **PDPA** governs the *collection, use and disclosure of personal data* by **organizations** in a manner recognizing both the ***right of individuals*** to protect their personal data and the ***need for organizations*** to collect, use or disclose personal data for purposes that a reasonable person would consider appropriate.
#### Dimensions
- **Accuracy of Personal Data** (reasonable effort to ensure accuracy and completeness)

- **Protection of Personal Data** (making reasonable security arrangements to prevent unauthorized access and hacking activities etc.)

- **Retention of Personal Data** (states which situations retaining is suitable and not suitable)

- **Transfer Limitation Obligation** (transfer of personal data outside of Singapore to other territories).
	- make sure that protection standard is comparable to protection required locally.
	- needs to be coded into contracts and agreements with 3rd-party vendors.
#### Additional Requirements
Requirement to designate a **data protection officer** to oversee data protection responsibilities within the organization and ensure compliance to PDPA.
- SOPs, policies, compliance requirements, liaising with PDPC
- i.e. NUS has a DPO supported by data protection and risk management office

#### Personal Data Protection (Amendment) Act 2020
##### 1. Increase in the cap of financial penalties
- from SGD 1 million to either 10% of annual turnover $\gt$ SGD10 million or SGD 1 million
- likely increased due to the SingHealth data breach incident $\textemdash$ regulator probably felt the initial fine sum was not enough in sending alarm to organizations
##### 2. Mandatory data breach notification
The original breach notification requirement (before amendment) was quite vague, was termed something like "as soon as possible to the relevant regulator" which was **ambiguous**

- need to report data breach as soon as practicable, $\lt 72$ hours after establishing the breach
- **significant harm** to individuals: leaked data is *sensitive in nature* 
	- substantial psychological and mental stress (i.e. health records, HIV test results etc.)
	- login information is leaked (account becomes transparent to the hackers) $\implies$ password reuse can result in password spraying attacks.

- **significant scale**: $\gt 500$ individuals affected (number of records involved)
- if not determined to be of significant harm and scale, then one can decide whether to notify customers.
#### Case Study: SingHealth Breach 2018
Fine was SGD 1 million and split: IHiS was fined $750,000 while SingHealth was fined $250,000 by the PDPC.
#### Case Study: Selfridges
Don't have a physical location in Singapore, only an office in the UK.
- PDPA **still applies** to Selfridges as they collect, use or disclose data within Singapore.
- Selfridge serve Singapore market and offer global delivery (create account, process cardholder data).
### Cybersecurity: Cybersecurity Act 2018
> [!tip] Cybersecurity Act
> The **Singapore Cybersecurity Act** is an act to require or authorize taking of measures to prevent, manage and respond to cybersecurity threats and incidents, to *regulate owners of CII and cybersecurity service providers* and matters related to them.
> - if one is not a CII or a CSP, then they don't need to comply to it.

> [!note] Critical Information Infrastructure
> **Critical Information Infrastructure** refers to computer/computer systems required for the continuous delivery of an essential service. 
> 
> The loss of compromise of such a computer/computer system will have a debilitating effect on the available of said essential service in Singapore.
> - 11 CIIs: energy, water, banking and finance, healthcare, land transport, aviation, maritime transport, infocomm, media, security and emergency services, government
#### Example: Marina Bay Sands
Services is more of retail and entertainment $\textemdash$ not essential.
- impact on a societal level is *limited to an extent* (reputational damage, however is present because it contains the name "Singapore").
#### Objectives*
- strengthen protection of CIIs against cyber-attacks.
- authorize CSA to prevent and respond to cyber threats and incidents.
- establish a framework for information sharing.
- establish a licensing framework for cybersecurity service providers (use a *light-touch approach*)
	- applicable to those with access to sensitive information from clients (i.e. penetration testing and managed SOC services)
	- for services which are relatively mainstream in the market and have a high impact on the security landscape.

$$
\begin{align}
\\\\\\\\
\end{align}
$$
#### Cybersecurity Amendment Act 2024
Key amendments include:
1. *Updating of existing provisions* relating to CII cybersecurity
	- requirement to report more types of incident $\textemdash$ supply chain incidents involving vendors.
	
2. Expansion of CSA's oversight to cover n*ew classes of regulated entities*
	- **Systems of Temporary Cybersecurity Concern (STCC)** $\textemdash$ computers for International events hosted in Singapore (i.e. Trump-Kim summit, IISS Shangri-La Dialogue).

	- **Entities of Special Cybersecurity Interests (ESCI)**  $\textemdash$ entities holding sensitive information or perform a function of national interests (i.e. educational institutions like NUS).
		- policymakers believe that universities collaborate with government agencies on projects with lots of sensitive data.
		- universities serve a national interest because they represent the country (important to upkeep reputation).
		- Life for head of security of ESCI faces higher liability and responsibilities (more effort is required for compliance).

	- **Foundational Digital Infrastructure (FDI)** $\textemdash$ companies that provide digital infrastructure services that are foundational to economy or way of life (i.e. Cloud Service Providers and data centres)
		- some CIIs use FDI infrastructure as well (i.e. build infra on top of AWS, Microsoft and Zoom or Oracle for data centre provisioning)

### Finance: Security and Futures Act 2001
> [!tip] Security and Futures Act 
> The **Singapore Security and Futures Act** relates to the regulation of activities and institutions in the *securities and derivatives industry*, including leveraged foreign exchange trading, of financial benchmarks and clearing facilities.
> - dealing mainly with investments
#### Objectives
- promote fair, orderly and transparent markets.
- *facilitate efficient markets* for the allocation of capital and transfer or risks.
- reducing systemic risk.
#### Part 5 Books: Customer Assets and Audits
**Division 1 $\textemdash$ keeping of books and providing of returns**
Holder of capital markets services license must keep books (i.e. do bookkeeping) that:
- sufficiently explain transactions and financial business of the organization
- enable true and fair profit-and-loss accounts and balance sheets to be prepared
- can be properly audited.

Books must be **retained** for at least five years

**Division 2 $\textemdash$ Customer Assets**
Relates to the handling of customer's assets (which should not be misused or misappropriated).

When a licensed capital-markets firm receives a customer’s money or assets, it must:
- use them only for the purpose agreed with the customer
	- must inform consumers about the transactions and uses of their assets and receive customer consent $\implies$ else deemed as mishandling of assets

- keep them safely in the required account or place until they are used
- maintain separate records for each customer’s money and assets.

**Division 3 $\textemdash$ Audit**
Licensed capital markets firm **must engage an auditor** to audit its accounts (mandated).
- for other business, auditing is recommended but not mandated.

A licensed capital-markets firm must:
- appoint an auditor to audit its accounts; and
- appoint a replacement as soon as reasonably possible if its auditor stops acting for the firm.

A person commits an offence if they intentionally try to prevent, delay or obstruct an audit or examination by:
- destroying, hiding or altering the firm’s books; or
- sending or conspiring with someone to send the firm’s books or assets out of Singapore.

The penalty is a fine of up to **S$100,000**, imprisonment for up to **two years**, or both.
#### Part 12: Market Conduct
Under the Security and Futures Act, there are a list of prohibited conducts.
- false trading and market rigging transactions: transaction is faked or rigged.
- market manipulation w.r.t. securities and security-based derivatives.
- providing false or misleading statements
- fraudulently inducing persons to deal with market products
- employment of manipulative and deceptive devices: design systems in a deceptive way to trap users.
- bucketing, price manipulation of derivative contracts
- dissemination of illegal transaction information
- continuous disclosure
##### Discussion: KTL ex-CEO false trading
KTL is a rigging equipment supplier return fresh food supplier.

KTL Global ex-CEO Tan colluded with Tang to create a **false appearance of active trading in KTL shares**.
- trading is not authentic.
- try to **inflate trading price**, so that it will not be delisted from SGX because of failing to meet minimum requirements (SGD 0.20 for 6 months).
	- want to avoid the risk of not having investors on the stock market.
	- KTL ran the risk of being delisted and labelled an "unvaluable company".

- CEO Tan violated the law and was sentenced to jail for 8 months for false trading.
#### Regulation of Business Environment in Singapore
Is the business environment in Singapore over or under-regulated?