The difference that we make is based on what we prompt.
- based on continuous thinking and research $\implies$ doing well requires substantial thinking
- what are the way to explore the questions in-depth
## Third-party
When we engage for example some consulting firm to give us advice, then we have third-party interactions, which can be quite broad.

We will focus on the following:
- *outsourcing governance*
- *cloud governance and regulations*
### Outsourcing
> [!note] Outsourcing
> Outsourcing is a business practice in which a company hires a third-party to perform tasks, handle operations or provide services.
> - typically when business is expanding and we have not enough resources to support all business operations
> - reduces ones workload by shipping it off to the third-party

 - could increase the inherent risks $\implies$ need to ensure third-party does their own due diligence and is compliant.
 - there might be some misconduct on the third-party's end
	 - monitoring of third parties become more difficult, since they are located offsite.
#### Example 1: DBS/Citi Outage, 2023
MAS sets an SLA for banks of $\le 4$ hours within a 12 hour period.
- however, both DBS and Citi's services exceeded this (from 3pm at Oct 14 to the next morning)
- main issue is because the data centre experienced technical issues in its cooling system during a planned upgrade.
	- temperature increase affected equipment

Banks' data centre provider Equinix found that the incident was caused by a vendor contractor, which incorrectly sent a signal to close the valves from the chilled water buffer tanks, which caused a huge disruption.
- DBS and Citi engage Equinix for their data centre management
- Equinix in turn subcontracted the vendor to control their cooling system.

On the vendor's end, why would a wrong signal be sent to the tank without verification and checks.

In the contracts between DBS/Citi $\leftrightarrow$ Equinix and Equinix $\leftrightarrow$ Vendor, are the SOPs and service requirements clear?

Quite a high portion of mistakes that cause outages and incidents are from their own vendors and contractors.
- becomes a problem for DBS which positions itself as a bank and a technology company as well $\implies$ impacts their reputations
- DBS may need to revise or adjust their outsourcing strategy

#### Example 2: CrowdStrike outage, 2024
In Windows systems, CrowdStrike's falcon is commonly used as an AV/EDR.
- software update is defective $\implies$ machine restart and caused computer users to see the BSOD.
- a large portion of the world runs on Windows and hence this cause lots of disruptions (i.e. Singapore Airlines' operations were disrupted).
	- commercial computers most likely use Windows

- incident illustrates a supply chain risk $\implies$ controlling the risk for these big brands 
	- upstream suppliers are Windows (global downstream consumers usually trust them). Any faults in their systems in their programs will affect consumers.
	- i.e. Bueno Aires airport does not use Windows systems by default to handle the airline-related work.
	- i.e. China market also use their own systems

- plausible solution is to isolate and test updates before launch $\implies$ this is very costly to implement such controls.
	- not all downstream uses have the budget and resources to conduct such tests.
#### Discussion: OVHcloud
Provide cloud services to the market in Europe. Indicates unintentional misarrangements.

In 2023, customers which engaged OVHcloud to backup their data.
- when data centre was burnt down, it was found out that backups were kept in the same data centre as live servers.
- one would expect OVHcloud to backup their data in additional regions (i.e. multiple data copies).
- because of the misconduct, the two companies sued OVHcloud.

On contract, one can set clauses to protect their interests and demand compensation if the contract is violated.
- one cannot fully protect oneself in contracts, since the data copy is already gone $\implies$ money and reputation is lost.
- as a consumer, it is impossible for us to verify if the vendor has replicated our data across data centres $\implies$ only can choose the reputable vendors.
#### Discussion: French Supermarket Refrigeration Systems Hack, 2026
Hackers pirated controllers supplied by Danfoss (Danish company), which controls the freezers and fridges.
- most supermarket cold aisles are connected to internet for remote maintenance and alerts.

Danfoss identified security flaws (simple default passwords as access control) and long recommended that customers install updates.
- cannot tell if the liability is at the vendor, Danfoss or the supermarket's (customer) side.
- how to collaborate with vendors to control cybersecurity risks.
#### Discussion: What drives decision to outsource vs build and run something in-house?
Related to the company's core competitive advantage
- highly likely, we will do it in-house (i.e. R&D, marketing) so that they won't lose their edge to competitors (no matter how expensive it is)
- for business activities less critical to competitive advantage, then it can be outsource

Costs, compliance requirements and in-house capabilities are secondary concerns that can explain whether outsourcing is required.
##### Grab's Mapping System
Different ride-hailing companies do not consider their mapping services as their key competitive focus.
- therefore, they will subscribe to external APIs and services
- for Grab, they consider this as a key mapping service $\implies$ want to transform themselves as a leading technology firm
	- mapping services is part of the advanced technology, which has alignment to their strategic focus.
##### DBS' digital transformation
Previously, DBS relied heavily on outsourcing cloud technologies.
- require an effective approach, since the success rate is low (~30%).
- from 85% outsourcing to 85% insourcing as part of digital transformation initiatives.
	- cost of outsourcing IT infrastructure is more than doing it in-house $\implies$ to decrease the problems and risk on the vendor-side.
- "digital to the core" focus.
- speed to market matters, but it will be slow and more troublesome $\implies$ slow down in the short term, but provides more benefits in the long run.

As a tech firm, DBS needs to start building up its capabilities.
- the effects of such a strategic shift is currently unknown.

#### Discussion: Capital One Cloud Strategy

#### Discussion: Boeing
One of the issues is the outsourcing of work $\implies$ cannot do all the work by themselves
- difficult to well-maintain and support everyone.
- it has a massive supply chain, but the capability to manage such vendors could be limited.
- having issues in re-entering into China's market.

Airbus' record is much more decent than Airbus, despite still outsourcing some of their work to external vendors.
## Vendor Risk Management
> [!note] Vendor Risk Management
> Vendor Risk Management involves ensuring that use of service providers and IT suppliers does not create unacceptable risks.
> - from MAS' POV

<u>Consists of 5 phases</u>
- **Planning** $\textemdash$ deciding the scope of outsourcing, need to outsource (if any) and the risks associating with outsourcing.

- **Due diligence selection** $\textemdash$ comprehensively assess the vendors to ensure that the vendor is reputable and can do the work.
	- acts as a protection mechanism $\implies$ demonstrate that our liability is limited and we have done our part
	- i.e. trying their product, visit the vendor's side, consult with other domain experts.

- **Contracting** $\textemdash$ right service level agreements signed with the contractors
	- often requires legal expertise, which many SMEs cannot afford and not know how to do
	- can become a bottleneck for managing the vendor risks
	- LLMs can potentially lower the barrier for contract drafting $\implies$ legal assistance contract drafting.
		- focus in a specific area (i.e. semiconductor etc.)
		- claim to offer services to draft good contracts

- **Monitor and Access** $\textemdash$ reviewing the vendor's performance
	- examples include onsite evaluation and vendor self-evaluation.

	- if regulatory bodies are involved such as MAS, then the requirements will be much more stringent (i.e. 5.8 monitoring and control of outsourcing arrangements)
		- periodic reviews at least on an annual basis to check the outsourcing arrangements.
		- can require substantial effort from the POV of the company which wants to outsource the work.

	- may not be practical to conduct on-site evaluations.
		- Microsoft may not allow NUS to physically visit their sites, unless NUS is considered as an important client $\implies$ depends on bargaining power
		- if one is a government client, then the monitoring and access will be easier.\

- **Termination** $\textemdash$ existence of an exit plan when required.
### MAS Outsourcing Guidelines
Summarize a few dimensions for controlling and managing vendor-related risks.
#### 5.4 Due diligence selection
Choosing the right vendor and allow companies to defend themselves.
#### 5.5 Outsourcing agreements and contracting
- performance, operations, internal controls and risk management standards.
- audit and inspection
- sub-contracting: could be easily forgotten (when vendor needs to hire sub-vendors) $\implies$ need to spell out:
	- in what way that subcontractors can be engaged by the main contractor
	- best practices for the contractor

- lack of this shows a lack of proper vendor risk management
##### Shopify and Supernova case
Supernova is a Singapore SME.
- Supernova engaged Shopify SG which handles the business component.
- actual data processing is handled by Shopify Canada

Private information of ~24k people were leaked in the data breach.
- PDPA notification is required as $\gt 500$ people's information were leaked.

Contracting with vendors and sub-vendors is required.
- Supernova should require vendors and sub-vendors that the data protection standard is the same as which is required in Singapore.
- However, none of their contracts have this clauses $\implies$ Supernova cannot hold the contractor's side to be liable.

Even though Canada's data protection law and Singapore's PDPA may have commonalities, there may exist differences.
- lack of clauses gives Shopify Canada leverage.
- both Supernova and Shopify SG failed at the contracting end.

Supernova was also questioned about the due diligence check on Shopify.
- the checks seem to be superficial and hence does not properly cover the due diligence selection.

Violation **might not always lead to a fine** (financial penalty), but may have other consequences as well (context-dependent)
- Both Shopify and Supernova is still a small organization (SME) and it might be hard for them to have the budget to hire legal and compliance officers (relive the pain).
	- Shopify SG unlikely can hire compliance and legal officers to ensure compliance to PDPA.

- considering the context, there is no material-level financial penalties.
	- financial penalties is only some means to educate or alert the involved parties.
	- requires some rectification of vendor risk management and contracting $\implies$ just send a signal, but not make them have a serious burden.
	- being more lenient with SMEs.

#### Discussion: who can conduct audits/expert assessments of the service providers and its subcontractors?
- client company's internal auditor
- client company's appointed external auditors
- service provider's external auditors (when contractually agreed)
- independent agents/experts appointed by the client company

Auditors are not always independent.
- for more important clients, the auditor wants to renew the audit contract with them (need to balance the scrutiny and thoroughness as well as not being too harsh on the company).
- for companies like Deloitte, they may also offer technology services aside from audit services.
- to increase the independence of auditors, what can we do?
#### Discussion: Amazon Exploitative Subcontracting
May not be too related with technology.
- client companies should try to regulate vendors as much as possible to decrease vendor risk.

New York mayor announced support for Delivery Protection Act  (is still a Bill that has yet to be approved) that would hold Amazon accountable for the exploitative business model.
- believe that Amazon have built subcontracting systems design to shield them from responsibility $\implies$ have bargaining power against subcontractors
- Amazon usually outsources last-mile delivery to subcontractors and so they require contracts
- Amazon makes the contract terms very harsh, shields them from contractors.
	- subcontractors would likely cause additional issues because they are required to hit the KPI set by Amazon.

New York rule that Amazon can no longer be able to outsource the last mile delivery.
- vendors have been heavily abused and the govt takes actions to stop it, despite vendor risk management being important.
- need to think of the rights that vendor has and what mechanisms can be put into place.
##### FoodPanda
Delivery riders handle the last-mile delivery.
