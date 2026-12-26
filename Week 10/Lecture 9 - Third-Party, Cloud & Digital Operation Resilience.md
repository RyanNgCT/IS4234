## Third-party
When we engage for example some consulting firm to provide professional advice, then we have engaged in third-party interactions.
- third party work can be quite broad in nature

We will focus on the following:
- *outsourcing governance*
- *cloud governance and regulations* (many orgs migrating from on-prem to cloud)
### Outsourcing
> [!note] Outsourcing
> **Outsourcing** is a business practice in which a company hires a ***third-party*** to perform tasks, handle operations or provide services to it.
> - typically when business is expanding and we have not enough resources to support all business operations (internal team's resources and capacity are limited)
> - reduces one's workload by shifting to the third-party

 Outsourcing could **increase the inherent risks** $\implies$ need to ensure third-party does their own due diligence and is compliant.
 - i.e. reputational, compliance and operational risks.
 - increase in risk may be due to: **service provider failure** to provide service (availability), **security breaches** or the service providers **inability to comply with legal/regulatory requirements**.
 - when internal team does the work, we can monitor and govern them through SOPs

 There might be some misconduct on the third-party's end.
 - monitoring of third parties becomes even more difficult, since they are **located offsite.**
#### Example 1: DBS/Citi Outage, 2023
MAS sets an SLA for banks of $\le 4$ hours within a *12-month period* (a hard rule).
- however, both DBS and Citi's services exceeded this threshold (outage from 3pm at Oct 14 to the next morning)
	- very likely that they receive warnings or fines as a result

Main issue is because data centre experienced **technical issues in its cooling system** during a planned upgrade.
- temperature increase affected hardware equipment, which affected the normal functionality of critical systems

Banks' data centre provider Equinix found that the incident was *caused by a vendor contractor* that Equinix engaged, who **incorrectly sent a signal** to close the valves from the chilled water buffer tanks, which affected the flow of chilled water for the DC's cooling system.
- DBS and Citi engage Equinix for their data centre management and Equinix in turn subcontracted the vendor to **control their cooling system**.
- illustrates issues with vendor and sub-vendor management.
##### Questions for the Lapses
1. On the vendor's end, why would a wrong signal be sent to the tank without enough verification and testing?
	- chilled water buffer tanks are considered to be critical equipment/assets.

2. In the contracts between DBS/Citi $\leftrightarrow$ Equinix and Equinix $\leftrightarrow$ Vendor, is the SLA and SOPs clearly defined?
	- relates to the allocation of responsibilities
	- SLA requirement as stringent as the one required of DBS by MAS?
$$
\begin{align}
\\\\\\
\end{align}
$$
##### Industry Trends in vendor contracting
Quite a high portion of mistakes that cause outages and incidents due to failures from vendors and contractors.
- becomes a problem for DBS which positions itself as a bank and a technology company as well $\implies$ impacts their reputation and cause them legal penalties.
- **Adjustment of strategic direction**: DBS may need to revise or adjust their outsourcing strategy and could consider moving back to insourcing instead.
#### Example 2: CrowdStrike Outage, 2024
In Windows systems, CrowdStrike's falcon is commonly used as an AV/EDR.
- software update was **defective** $\implies$ machines reboot and cause users to see the BSOD (recovery mode).
- a **large portion** of the world runs on Windows and hence this cause lots of disruptions (i.e. Singapore Airlines' operations were disrupted).
	- operations need to switch to manual pen-and-paper.
	- commercial computers more likely to use Windows.

Incident illustrates a **supply chain risk**.
- upstream suppliers are Windows (global downstream consumers usually trust them). Any faults in their systems in their programs will affect millions of consumers.
- Impact is still widespread, although a limited handful of areas are not affected by this issue.
	- i.e. Bueno Aires airport **does not use Windows systems by default** to handle the **critical** airline-related work (also don't use manual systems).
	- i.e. the China market also use their own systems.

We have to continuously test and monitor vendors to ensure that the meet the service level and obligations in the contract, but it is very hard in reality.

A plausible solution is to isolate and test updates before launch $\implies$ very costly to implement such controls.
- systems are updated automatically, so controls to prevent similar reoccurrences may not be very effective.
- not all downstream uses have the budget and resources to conduct such tests.
#### Discussion: OVHcloud
Provide cloud services to the market in Europe that serves small and medium enterprises mainly.
- has a SG office.
- did not meet the SLA that they guaranteed to their clients and lied about their practices.

In 2023, customers Bati Courtage and Bluepad which engaged OVHcloud to store their data
- paid the CSP more to backup their data and so one would expect OVHcloud to backup their data in **different regions and geolocations** (i.e. multiple data copies).
- when data centre was burnt down, it was found out that **backups** were kept in the **same data centre** as the live servers (both are irrecoverable).
- because of the misconduct, the two companies sued OVHcloud.

On contract, one can set clauses to protect one's interests and demand compensation from the CSP if contract terms are violated.
- CSP will likely need to compensate their clients.
- cannot fully protect oneself in contracts, since the data copy is already gone $\implies$ work is delayed, with possible reputation is lost (how to measure this financial value).
- as a consumer, it is **almost impossible to verify** if the vendor has indeed replicated the data across multiple data centres $\implies$ only can choose the more reputable vendors (i.e. AWS is "less likely" to lie).
	- very hard to detect from meeting and auditing the cloud vendors.
	- going with more reputable vendors come with additional costs.
#### Discussion: French Supermarket Refrigeration Systems Hack, 2026
Hackers pirated controllers supplied by Danfoss (Danish company), which controls the temperature freezers and fridges.
- most supermarket cold aisles are connected to internet for remote maintenance and alerts for system failures.
- hackers **disabled alarm systems** before **tampering** with thermostats or extending the defrost program by several hours to bypass alarm systems.
	- defrost is a "legitimate" program allowed

Investigation found that asset firmware were very outdated
- Danfoss identified **security flaws** (used simple/default passwords as access control) and had long recommended customers to install updates or replace outdated systems.
- cannot tell if the liability is at the vendor, Danfoss or the supermarket's (customer) side $\textemdash$ cannot tell if update instructions were clear
- how to closely collaborate with vendors to control cybersecurity risks.
#### Discussion: What drives decision to outsource vs build and running in-house?
Is the **work** to be done **directly related** to the company's ==**core competitive advantage**==.
- highly likely that companies will do these tasks (i.e. R&D, marketing) in-house so that they **won't lose their competitive edge** over competitors (no matter how expensive it is)
- for business activities less critical to competitive advantage because there is *less value-add* (i.e. manufacturing)

Costs and resources, compliance requirements, efficiency and security concerns are **secondary concerns** that can explain whether outsourcing is required.
- possible that the company has **no capacity** for an in-house team.
- does the business activity require strict compliance or not?
##### Grab's Mapping System
Other ride-hailing companies in the market do not consider their mapping services as their key competitive focus.
- other companies will subscribe to external APIs or open-source mapping services
- for Grab, they consider this as a **core competitive advantage** that they want to build up $\implies$ want to transform themselves as a leading technology firm
	- mapping services is part of advanced technology-related services, which is aligned to their strategic focus.
	- thus, prefer to do it internally.
##### DBS' digital transformation
Previously, DBS **relied heavily** on outsourcing cloud technologies.
- require an effective approach, since the success rate is low (~30%).
- went from 85% outsourcing to *85% insourcing* as part of digital transformation initiatives.
	- costs of outsourcing IT infrastructure is **more** than doing it in-house $\implies$ to decrease continuous problems and risks on the vendor-side.
	- still have some portions of the business still needs to be outsourced eventually.

- bank has a "digital to the core" focus, by equipping employees with digital skills.

- speed to market matters, but it will be slow and more troublesome $\implies$ slow down in the short term, but provides **more capabilities and benefits** in the **long-run**.
	- allows for more control about what the company want to deliver

As a tech firm, DBS needs to start building up its capabilities, but the effects of such a strategic shift is currently **unknown** and not discloses.
#### Discussion: Capital One Cloud Strategy
Claims to have a cloud-first approach. First for a financial institution.
- keep the assets "as light as possible" and focus resources elsewhere.
- context and competition environment is different from DBS.
#### Discussion: Boeing
One of the issues is the **outsourcing of work** to contractors and subcontractors
- cannot do all the work by themselves and thus need to outsource $\implies$ gives rise to a massive supply chain that they may not have the capability and resources to manage.
- difficult to well-maintain and support everyone.
- Boeing has issues in re-entering into China's market due to problems caused by their aircraft.

Airbus' performance record in outsourcing/vendor management is **much better** than Airbus, despite **still outsourcing** some of their work to external vendors.
- Airbus is somehow still able to seek a balance between cost and efficiency vs security and reliability.
## Vendor Risk Management
> [!note] Vendor Risk Management
> **Vendor Risk Management** involves ensuring that use of service providers and IT suppliers does not create unacceptable risks.
> ![vendor-risk-management|610](../assets/vendor-risk-management.png)

Consists of *5 phases*: Planning, Due diligence selection, contracting, continuous monitoring and assessment, as well as termination
- based on MAS Outsourcing Guidelines, which summarizes a few dimensions for **controlling** and **managing** vendor-related risks.

MAS continuously reviews the FI's implementation of guidelines, the quality of board/management oversight, internal controls and risk management wrt outsourcing risks.
### 1. Planning 
Deciding the *==scope and context==* of outsourcing, if there is a need to outsource the work and the risks associating with outsourcing.
- assessment of the ***internal need*** (capacity, limitations) and external environment (compliance )
### 2. Due diligence selection
Comprehensively assess the vendors to ensure that the vendor is **reputable** and **can do the work.**
- for companies' best interests and own good.
- we need to have some on-paper evidence, so that it can act as a protection mechanism when something does wrong and there are legal disputes $\implies$ demonstrate that our liability is limited and we have done our part
	- *i.e.* trying their product solutions, visit the vendor's side, consulting with other domain experts to figure out if they are a right fit as a vendor.
#### MAS Guidelines 5.4 Due diligence selection
Choosing the right vendor and allow companies to **defend themselves**. Can be based on a few factors, such as:
- **experience and capability** to implement and support the outsourcing agreement
- **financial strength and resources** (similar to a credit assessment of the service providers) $\textemdash$ review of business strategy & goals, audited financial statements, strength of commitment of sponsors and ability to provide service under adverse conditions
- **corporate governance, business reputation & culture, compliance, pending/potential litigation**
- security and internal **controls**, **audit coverage**, **reporting and monitoring environment.**
- **Risk management framework & capabilities** $\textemdash$ TRM and BCP for the outsourcing arrangement.
- **DR arrangements and DR track record**
- **Reliance** on **subcontractors** and success in dealing with them.
- **Insurance coverage**
- **External environment** (political, economic, legal etc.)
- ability to **comply with applicable laws** via **compliance record**
$$
\begin{align}
\\\\
\end{align}
$$
### 3. Contracting
Draft proper contracts with correct service level agreements, to be signed within the client and the contractor/vendor.
- often requires **legal expertise**, which many SMEs **cannot afford** and don't know how to do.
- can become a bottleneck for managing the vendor risks
- LLMs can potentially lower the barrier for contract-drafting $\implies$ legal-assist contract drafting.
	- development companies claim to specialize in a specific area (i.e. semiconductor, data etc.)
	- claim to offer services to draft contracts
#### MAS Guidelines Sect 5.5 Outsourcing agreements and Contracting
Elements that are required in contracts.
scope of the outsourcing arrangement
- performance, operations, internal controls and risk management standards.
- audit and inspection
- monitoring and control
- confidentiality and security, business continuity management
- notification of adverse developments
- dispute resolution
- default termination and early exit (i.e. when there is a change in ownership or breach of security/confidentiality)

- ==**sub-contracting**==: could be easily forgotten clause, but need to have clauses to regulating their practices in engaging sub-contractors
	- in what way that subcontractors can be engaged by the main contractor? what work can only be done internally by the contractor?
	- best practices for contractors to follow?

- lack of this shows a lack of proper vendor risk management
#### Poor contracting example: Shopify and Supernova case
Supernova is a *Singapore SME* looking to move online and accept online payments.
- Supernova engaged **Shopify SG** to handle the **core business activities and deals**, with the actual data processing work is handled by Shopify Canada.
	- **outsourced** the engineering work to **Shopify Canada**, which was hacked by their own Philippine-based service contractor.

Private information of ~24k people were leaked in the data breach.
- PDPA notification is **required** within 3 calendar days, as $\gt 500$ people's information were exposed.
- PDPA protection clause deals with Transfer Limitation Obligation $\textemdash$ transferred data must receive similar cybersecurity protections as when transferred within SG, as required under PDPA.

To ensure that similar cyber provisions, the **contracting** with vendors and sub-vendors **should have clauses** for such issues.
- Supernova should require vendors and sub-vendors that the data protection standard is the same as required by PDPA.
- However, none of their contracts (between Supernova and Shopify SG or between Shopify SG and Shopify Canada) have such clauses $\implies$ Supernova **cannot hold** the contractor's side as liable.

Even though Canada's data protection law and Singapore's PDPA may have commonalities, there might be differences in the two.
- lack of clauses gives Shopify Canada *leverage and room to defend itself* $\implies$ difficult to ask for compensation or negotiate liability.
- both **Supernova** and **Shopify SG** failed on the contracting end and breached the Transfer Limitation Obligations.

Supernova was also questioned about the **due diligence** check on Shopify
- argued that they had a 2018 due diligence exercise for ascertaining Shopify's credibility as a vendor, but the ***checks seem to be superficial*** and they do not uphold due diligence properly.
$$
\begin{align}
\\\\\\\\\\\\
\end{align}
$$
##### Result
Violation ==**might not always lead to a fine**== (financial penalty), but may have other consequences as well (context-dependent)
- Both Shopify and Supernova is still a small organization (SME) and it might be hard for them to have the budget to hire legal and compliance officers (relive the pain).
	- Unlikely that Supernova can hire legal officers to handle all the contracting terms and clauses $\implies$ probably would not hire professional consultants for such purposes.

Considering the context, there were **no material-level financial penalties.**
- financial penalties is only **some means** to educate or alert the involved parties.
- requires some rectification of vendor risk management and contracting $\implies$ just send a signal, but not make result in serious financial burden through penalties.
	- more lenient with SMEs.
- even with the same law, the eventual decision could be different (due to differing application based on the size of the company).
### 4. Monitoring and Assessment
Reviewing vendor's performance, which can include onsite evaluation and vendor self-evaluation.
- if regulation is looser, this is a recommendation and is **not compulsory**.
#### MAS Guidelines Sect 5.8 Monitoring and control of outsourcing arrangements
If regulatory bodies are involved such as MAS, then the requirements will be **much more stringent** (i.e. MAS Outsourcing Guidelines Sect 5.8 monitoring and control of outsourcing arrangements)
- **maintain a register** of outsourcing arrangements and ensure that the register is readily accessible for management/board review.
- establish **multi-disciplinary outsourcing management groups** with people from different expertise (i.e. legal, compliance, finance) to ensure all relevant requirements are met.
- **outsourcing management control** to continuously monitor and control the service
- **periodic reviews** at least on an **annual basis** to check the outsourcing arrangements.
	- can require substantial effort from the POV of the client company.
	- retrieve relevant audit and certification documents and visits to vendor sites.
- reporting policies and procedures.

**May not be practical** to conduct on-site evaluations in reality.
- Microsoft may not allow NUS to physically visit their sites, unless NUS is considered as an **important client** $\implies$ depends on the company's bargaining power
- if one is a government client, then the monitoring and access will be easier.
#### Discussion: who can conduct audits/expert assessments of the service providers and its subcontractors?
MAS allows for audits to be carried out by any of the following (i.e. all are acceptable):
- client company's internal auditor (i.e. DBS)
- client company's appointed external auditors
- service provider's external auditors (when it has been contractually agreed)
- independent agents/experts appointed by the client company

Decision depends on company's risk assessment of the vendor's side and the context.

<u>Auditor Independence</u>
Auditors are **not always independent** (or "super-independent")
- for more important clients, the auditor would want to **renew the audit contract** with them (need to seek a balance between scrutiny and thoroughness and not being too harsh on the company).
	- results in decrease in independence.
- for companies like Deloitte, they may also offer technology services aside from audit services.
- still aim to increase auditor independence as much as possible (even though it cannot be 100%).
$$
\begin{align}
\\\\
\end{align}
$$
#### Discussion: Amazon Exploitative Subcontracting
About **balancing** the governance vendor risk, while balancing their rights.

Not exactly related to technology.
- client companies should try to regulate vendors as much as possible to *decrease vendor risk*.
- Amazon usually outsources last-mile delivery to subcontractors and so they require contracts to protect themselves from vendor risks.

New York mayor announced support for **Delivery Protection Act** (still a Bill yet to be approved) that would hold major corporations accountable for the exploitative business model.
- believes that Amazon have built subcontracting systems are designed to shield them from responsibility $\implies$ have bargaining power against subcontractors
- Amazon makes the contract terms/SLA ***very harsh***, which shields them from contractors and their responsibilities $\textemdash$ found to have dictated hiring standards, delivery routes with unreasonable productivity KPIs and workplace expectations.
	- contractors have limited bargaining power.

- subcontractors could cause **additional issues and accidents** because they are required to hit the KPI set by Amazon, if not the subcontractor would face penalties.

Delivery Protection Act rules that Amazon can **no longer outsource** last mile delivery.
- contractors/vendors have been heavily abused and the govt decide to take measures stop it, despite vendor risk management being important.
- need to think of the rights of vendors and what are some fair governance mechanisms can be put into place to protect them.
#### Discussion 2: FoodPanda
Delivery riders are the "subcontractors" which handle the last-mile delivery of food orders.
- there will be penalties for delivery riders if the delivery is delayed.
### 5. Termination
Existence of a clear exit plan where required.
- backup vendors to fall on
## Cloud Computing Governance
Cloud Service Providers are a **important stakeholder** for third-party governance. Depends on company's assessment of risks.

Different types of Cloud Services available in the market (depending on each company's needs)
- ==🟠**public cloud**== $\textemdash$ 3rd party offering computing storage, software services  to **multiple customers**
	- easiest, most affordable to start with. These are "preferable for nearly every use case".
	- for companies w/o major privacy concerns, those enjoying pay-as-you-go or those lacking IT resources and expertise
- ==🟠**private cloud**== $\textemdash$ dedicated cloud infra for a single organization that is either hosted internally or externally
- ==🟠**hybrid cloud**== $\textemdash$ combination of both private and public cloud services as separate entities.
	- seems like a balanced approach, but it is more troublesome to maintain

	![types-of-cloud-models|590](../assets/types-of-cloud-models.png)


> [!success] Benefits of Cloud Computing
> - provision of **economies of scales** and **enhancing operational efficiencies**
> - delivery of **cost savings** to consumers
### Cloud Computing Risks
MAS *recommends* that FIs:
- develop **public cloud risk management strategy** that considers unique characteristics of public cloud services
- implement **strong controls** (i.e. IAM, cybersecurity, data protection, crypto-key mgmt)
- expand cyber ops to **include security** of public cloud workloads
- manage **cloud resilience, outsourcing, vendor lock-in and concentration risks.**
- ensure staff have **adequate skills** to manage workloads and risks.

MAS currently **does not require** FIs to go with a *multi-cloud approach*. They give practitioners the flexibility for such decisions.
#### Discussion: DBS's hybrid cloud approach
Takes on a hybrid cloud approach due to their ==**business nature** and **compliance requirements**==.
- *worked with Oracle* to developed their own private cloud $\textemdash$ for *more sensitive information*, provides more control, for security and compliance
- has a public cloud element for **non-sensitive or low-risk traffic/information**, which results in *some level of cost savings*.
	- public website traffic which contains promotional or marketing materials
<br>
- not every company, especially SMEs have the **budget** and **bandwidth** to create and maintain their own private cloud
	- using a combination of models can be very expensive which is affordable for larger corporations

- **compliance risks** is another issue that companies should take into consideration
##### Multi-cloud strategy
Embraces a multi-cloud infrastructure approach to **manage their concentration risks** $\implies$ avoiding a single point of failure
- this kind of risk is often discussed and encouraged by regulators such as MAS.
- if only have one CSP, then the impact is very high if their service goes down. So DBS engages **multiple service providers**.
	- from *security and operational resilience* POV, this is *ideal* $\implies$ greater resilience, scalability and reduced infrastructure costs.
- could be quite difficult to maintain and deploy in reality.
#### Example: Grab
Many companies claim to also follow a multi-cloud approach.

Grab claims to engage both AWS and Microsoft Azure.
- most of their work is routed through AWS rather than Azure $\implies$ education and staff training, coordination and planning is more troublesome such an approach.
- need to have the **bandwidth** to afford and determine if such a strategy is **necessary** from a **regulatory compliance** perspective.
#### Discussion: CapitalOne Cloud Strategy
US financial institution that adopts **pure-public, single cloud approach** $\textemdash$ closed their last data centre in 2021. They will be regulated by MAS if they operate in Singapore.
- Quite rare for financial institutions, since they handle sensitive info that should be kept on-prem.
	- use a serverless approach by engaging AWS as their CSP (i.e. do not have on-prem servers) $\implies$ "pioneering" approach

- FIs are more likely to be hacked due to the valuable financial and data assets that they handle in daily operations.
- CapitalOne probably did some *risk analysis/feasibility analysis* and found that this is arrangement suits them.
	- probably have full trust in AWS' framework for multi-region deployment
#### Discussion: AWS Decision Framework for multi-region deployment
Have a set of questions to answer to determine:
- has *some form of resilience* through multiple models offered to their clients and consumers.

AWS Data Centres in the Middle East (UAE) were *bombed by autonomous drones*, due to geo-tensions between Iran and Israel.
- clients assume that the disruption was temporary as AWS is expected to have disaster recovery plans as a "reliable operator", but in reality, the data centres are still under maintenance.
	- bombing risk is very low, but it is possible (non-zero probability)
	
- shows that if we only that we distribute our resources in one availability zone, then this is not pool-proof $\implies$ split across Asia, US, Europe etc.
	- companies may not be incentivised to spread their workloads across multiple zones due to higher costs.

> [!warning] Remark
> A company’s choice of cloud model depends on its **assessment of the associated risks** via feasibility analysis etc.
### Cloud Service Models
Infrastructure, Platform and Software as a Service models
- different models would translate to **varying degrees of control or responsibility** that falls  under the consumer or the CSP.
	![cloud-service-models|430](../assets/cloud-service-models.png)
#### Discussion: Which of the following responsibilities always owned by the CSP?
The **==liability, accountability and responsibilities==** matter on how to govern cloud technologies.

Only the **physical hosts, network and data centre**, as well as **virtualization layer**.
- physical layers are offered **as a package**, no option for customization.
- other layers offer the ability to *customize or manipulate* them.
	- responsibility *always goes to the CSP* for **physical layers**. 
	- For the rest of the layers, responsibility is **dependent** on the model that is provided $\implies$ both stakeholders need to well-manage the layers under their care (i.e. "Shared Responsibility Model".

- obviously there may be edge cases where virtualization layer or hypervisor is open for customization, but this is not common.
### CSA STAR Program
Proposed by the Cloud Security Alliance, a non-profit org who **promotes best practices for security assurance** within Cloud Computing and provide **education** on the uses to help secure all other forms of Computing.
#### SSRM
Formulated the *Shared Security Responsibility Model* (SSRM).
- CSPs should adhere to SSRM whereby consumer's security team **maintains some responsibilities** for security and CSPs also take some responsibilities but not all.
- depends the service models that consumers engage in.

Practitioners like AWS ==endorses this model==
- **client**'s responsibilities relates to **security in the cloud**, while **AWS's** responsibility is **security over the cloud**
- responsibility is based on what one can control.
#### Certification Scheme
**Security, Trust, Assurance and Risk**, to help customers assess and select CSPs through self-assessment, 3rd party audit and continuous monitoring.
- leverages requirements of ISO/IEC 27001 and CSA Cloud Control Matrix
##### CSA STAR Level 1
- achieved through **self assessment questionnaires**, more suited for **SMEs in *lower-risk environments***, with limited business impacts
	- submission of *consensus assessments initiative questionnaires* $\implies$ based on the CSA Cloud Control Matrix (CCM) **control list**

	- is a **cost effective way** to **signal** that the company has **spent some effort** in terms of cloud security to ==*improve trust and transparency*== $\implies$ does not apply to everyone (and is not that reliable)

	- want to offer **increased transparency** around security controls that they have in place
##### CSA STAR Level 2: Third Party Audit
- allows orgs to build off other industry certifications and standards 
- need to engage an **independent third party auditor** to audit the organization's operational environment to certify compliance with the 197 controls per CCM v4

- recommended for those operating in a ***medium- to high-risk environment*** and already adhere to the following: ISO 27001, System and Organization Control (SOC) 2, GB/T 22080-2008 (China ISMS Protection), GDPR
	- requirement for CSPs is more stringent and higher for this certification level

- **cost effective way** to *==increase assurance for cloud security and privacy==*.

- *variants* include STAR attestation for SOC 2, STAR certification for ISO/IEC 27001 and C-STAR for Greater China Market.
##### Example: Zoom and OVHCloud
OVHCloud US received STAR Level 1 certification.
- self-assessed and the reliability is with question.

Zoom received a CSA STAR Level 2.
- between OVHCloud and Zoom, the latter demonstrates **higher effort** and **better security controls** who are audited by independent third-parties.
- this program is not only for typically CSPs, but if **client users who engage CSPs** to deliver their services to their consumers $\implies$demonstrates that the management of infrastructure is sound.
### Local Cloud Standards
#### 1) SS 584: 2020 Specification for multi-tiered cloud computing security
Focused on fostering CSPs and enhance competitiveness through adoption of cloud services aligned with regulations.
- a.k.a. MTCS
- Compulsory requirement for **govt agencies,** but is a guidance and recommended  standard approach for the market.
- has a 2026 version in the market, first published in 2013. Updates incorporate developments in cloud technology.
##### Multi-Tier Cloud Security (MTCS)
A **certification standard** covering **multiple tiers of cloud security**, developed under the Information Technology Standards Committee for CSPs in Singapore.
- world's first cloud security standard
- based on the types of services that the CSP offers (i.e. IaaS, PaaS, SaaS etc.)
- enables CSPs to demonstrate different levels of business criticality and data sensitivity.
#### 2) TR 62: Guidelines for Cloud Outage Incident Response*
Is a technical reference for Business Continuity Management and Disaster Recover.
- clarifies how to respond to outages in cloud (with a focus on outages associated with operational mistakes, infrastructural failures and environmental issues).
- excludes outages from cybersecurity and malicious attacks.
$$
\begin{align}
\\\\\\\\\\
\end{align}
$$
### US FedRAMP
Federal Risk and Authorization Management Program.
- **standardized approach** to security assessment, authorization and continuous monitoring for CSPs.
- leverages the NIST SP-800 series as its **baseline** for implementation.

If an organization wants to provide services for the US government agencies, then they need to be compliant with this.
- compliance is a **requirement before working** with government agencies as their CSP.
- **formal and stricter** approach as compared to SG, with a lot *more security controls and audits* required
	- acts like some form of QA for the US government.
	- independent security assessment by a third-party assessment organization (3PAO).
	- compliance with Federal Information Security Management Act (FISMA).

- Govt Agencies use FedRAMP compliance list to determine the list of CSPs that can work with them.
#### Examples
- AWS GovCloud (US) granted a Joint Authorization Board Provisional Authority-to-operate and multiple agency authorizations (high impact)
- AWS US East-West granted a Joint Authorization Board Provisional Authority-to-operate and multiple agency authorizations (moderate impact)
### Local Regulation
**Currently no formal restriction** of CSPs that govt agencies can adopt and it is still up to the public agency to conduct *due diligence selection process*.
- but internally, still have a recommended list (but not formalized).
#### Digital Infrastructure Bill, 2026
Passed by parliament on 7 Oct 2026.
- good news with a greater amount of trust in collaborating with more heavily audited CSPs/DCs.
- But, CSPs will have *more compliance work* to do (licensing would be an issue for them).
- the bill **resembles FedRAMP** in the US and **complements the Cybersecurity Act** (requirements for major *Foundational Digital Infrastructure* concerning cloud services).

Licensing schemes to be strengthened:
1. **security and resilience** of major cloud services and data centres (use of a quantitative way to categorize the major CSPs and data centres)
	- Previously, CIIOs did not have restrictions when choosing their CSPs.
	- CIIOs and govt agencies can probably only choose from a list of licensed providers future $\implies$ CIIs are important for many daily aspects, so it makes sense to regulate them.
	- but, we don't want to overregulate them which may be an obstacle to innovation.

2. **environmental sustainability** of **data centre operations** in Singapore
	- Data Centre (DC) operators with a critical IT load of $\ge 3$MW will be licensed.

At the same time, regulators should not over-regulate the market which may hinder innovation and drive away some service providers.

High chance that it is going to be passed, even after the consultations with practitioners.





