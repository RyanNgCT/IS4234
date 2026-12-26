### Prager Metis
Settled with the SEC US$1.95 million for their audits with FTX as they had been accused of violating US auditor independence rules.
- From Feb 2021 to Apr 2022, Prager issued two audit reports for FTX.
- SEC alleged that Prager did not adequately assess if they had the competency and resources to undertake the audit $\implies$ charged with **negligence-based fraud** as it helped its clients to break federal securities laws.
	- centred not so much on Prager's relations with FTX, but rather on the agreements that it made with numerous (62) clients
	- remedial actions: independent consultant to review policies and procedures, abide by restrictions when accepting new clients.
	- the transfer of $4 billion worth of FTT was transferred off the subsidiary Alameda Research, no excuse to **miss such an important lapse**.
	- audit firm can defer these costs to insurance, with no individual being held accountable.

- SEC seeks:
	- an **injunction** $=$ lasting court order to stop Prager from violating securities laws
	- **disgorgement plus prejudgment interest** $=$ give up profits plus some amount of interest (for period before judgement) associated with auditing that violated the laws
	- **civil penalty** $=$ additional monetary fine intended to punish the misconduct and deter future violations.

Similar to Supermicro story.
- controlled by CEO's brother.
#### Q1. What is the indemnity clause in this case and why does including it in the agreement compromise an auditor's independence?
The indemnity clause essentially says that Prager's clients would indemnify the company from the sanctions and financial penalties arising from inaccurate or incomplete information withheld during audits (provided that Prager complies with professional standards).

This means that the clients had essentially released Prager from liabilities arising from its auditing services and cannot accuse them of not finding lapses, where the information was "inaccurate" or "incomplete".

![tut6a-q1a|450](../assets/tut6a-q1a.png)
![tut6a-q1b|600](../assets/tut6a-q1b.png)

Shift responsibilities, require clients to provide them with complete information.
- as an auditor, you are obligated to fulfil their professional due diligence to identify the red flags and loopholes $\implies$ if they fail to do so, then they have effectively failed in their job and can be held as liable.
- will be less independent and less motivated to fulfil their due diligence.
$$
\begin{align}
\\\\\\
\end{align}
$$
#### Q2. What is the auditor independence Rule 2-01 of Regulation S-X?
Auditors need to be independent in fact and in appearance to ensure their objectivity and impartiality. They must be capable of exercising objective and impartial judgement on matters pertaining to the scope of their engagement with the clients. In addition, someone who knows all the details of said auditor's relationship with their clients (if any), should be able to believe that the auditor can still make fair and unbiased judgements.

![tut6a-q2|600](../assets/tut6a-q2.png)

#### Q3. What are some specific circumstances that are *inconsistent* with the auditor independence requirements?
Examples include conflicts of interests between the auditor and its audit client, having the auditor in the position of auditing its own work, having the auditor act as an employee or manager within the audit client's company or if the auditor acts as an advocate for its audit client.

There is a long list of these circumstances.

#### Q4. Identify one company and explain how a specific policy or practice adopted by its board of directors helps safeguard the independence of its external auditor. Support your answer with evidence.
OCBC 2025 Annual Report, page 66.
- details how to ensure independence of auditors on OCBC's board.
- audit committee list the non-audit services which **cannot be provided** by external auditors.
	- which kind of services they can engage auditors to provide.

- quantified on a financial manner $\textemdash$ permitted non-audit services with fees requiring $\gt$ $250k per engagement requires **additional approval** of the OCBC Board Audit Committee.

- for smaller transactions (involving auditing work), this is based on their own categorization

### Capital One Cloud Governance
Capital One is a large publicly listed FI in the US
- adopted a "cloud-first" strategy with AWS as its primary partner.
- migration evolved to fully public-cloud native model by 2020, with Capital One closing its final data center in 2021.
- prior AWS engineer exploited a misconfigured firewall to conduct the hack.

#### Q1. In this incident, how were the responsibilities shared between Capital One and AWS?
The responsibilities were divided in a shared-responsibility model.

The IT and infosec team at Capital One were responsible for developing and deploying cloud programs and the security of data in the public cloud environment respectively. The security team was also responsible for configuring and understanding the use of features such as the metadata service and ensuring that they had security controls atop of cloud infrastructure which it did not control of.

Meanwhile, AWS was responsible for ensuring the security of the underlying cloud infrastructure.

![tut6b-q1|570](../assets/tut6b-q1.png)

##### Addendum
WAF is **in the cloud**, which is under the client's control. The liability and responsibility lies with Capital One.
- AWS was not found legally responsibly
- Capital One was fined US$80 million
$$
\begin{align}
\\
\end{align}
$$
#### Q2. Research and identify the current cloud governance arrangement at Capital One.
Capital One currently adopts a serverless-first approach where they eliminate overhead related to infrastructure to use serverless systems. They emphasize on operational excellence, with regard to how the cloud systems are designed, deployed monitored and optimized for long-term performance and reliability. Their serverless strategy involves automating infrastructure and deployment, designing their systems to be resilient against failures and outages, increasing visibility and observability and continuously improving and refining their cloud architecture.

[Article](https://www.capitalone.com/tech/cloud/serverless-operational-excellence-5e-framework/)

Introduced quite a few arrangements.
- lots of sharing sessions about their cloud governance.
#### Q3. Comment on Capital One’s “cloud-first” strategy. Do you believe their full public cloud approach is likely to become the standard for similar financial institutions?
It is unlikely that this is the case if the financial institution cares about the confidentiality and availability of customer data, particular pertaining to sensitive customer information.

From the 2019 data breach, it is clear that hosting their data and IT infrastructure on the cloud has shortcomings, such as the potential for insider threats to misconfigure security controls and leak customer PII, breaching confidentiality.

Having customer data being handled on a public cloud also poses some level of risk, since client companies (i.e. financial institutions) have limited control and visibility over the physical hardware and environment, which they would able to otherwise in a private cloud environment where data centres are often on-premise. Building on this point, if there is an outage at the Cloud Service provider, then the availability impact on banking and financial services could be catastrophic for the financial institutions that operate them, since this remains out of their control.

Thus, it is more likely that financial institutions would want to have their cloud infrastructure contributing to their daily operations running on-prem or on a private cloud model, as opposed to a public cloud mode.

[SentinelOne Article](https://www.sentinelone.com/cybersecurity-101/cloud-security/private-vs-public-cloud-security/)

- Trust Bank also uses AWS for their operations, management and scalability.
	- risk wise, this is more concerning.

- Risk-based approach, with many factors
	- depends on the context of the bank, as long as they can justify the risks.