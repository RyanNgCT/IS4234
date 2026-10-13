### The California Consumer Privacy Act
#### Q1. Who are the ones that do not need to comply with CCPA? (Select all that apply)
==a. Not-for-profit entities in California==  
==b. Public agencies in California==  
c. A start-up in California that is involved in the data brokerage business with an annual revenue of $10 million  
d. None of the above

#### Q2. Which of the following data protection laws *always* imposes the highest maximum financial penalty for data breaches or non-compliance?
a. Singapore’s PDPA  
b. The EU’s GDPR
c. California’s CCPA/CPRA  
==d. None of the above==

Dependent on a case-by-case basis.
#### Q3. Explain the following rights.
*a. The right to opt-out* $=$ being able to request that businesses stop the sale or sharing of their personal information to other parties.
*b. The right to non-discrimination* $=$ not being denied services or unfairly treated (by means of being charged higher prices or given products or services of lower quality) as a result of the consumer exercising their rights.

#### Q4. In 2025, if a company is required to comply with the CCPA and fails to uphold any of the data rights mentioned above, affected California residents can sue the company for violating the CCPA.

The rights currently guaranteed by CCPA are:
- The right to know
- The right to delete
- The right to opt-out
- The right to non-discrimination
- The right to correct
- The right to limit

a. True  
==b. False==

CCPA's right to action is limited to certain data breaches resulting from inadequate security.

### Sephora Incident
**Abstract**
On August 24, 2022, the California Attorney General’s Office announced a settlement with Sephora, Inc., a French multinational personal care and beauty products retailer. The settlement, reached with Sephora USA, Inc., requires Sephora to pay $1.2 million and comply with several injunctive terms. According to the Attorney General’s announcement, this action followed an "enforcement sweep" of online retailers conducted by the office.

- action taken against Sephora USA, Inc.
#### a) What is Global Privacy Control (GPC), and why has it become an important mechanism in the enforcement of consumer data privacy rights under regulations like the CCPA?
Global Privacy Control functions like a data switch to indicate to organizations to stop selling or sharing their personal data. It is a proposed technical standard to reflect the CCPA's right to opt-out by sending such an option to signal their intentions in an easy manner. GPC is one of the options available for consumers to opt-out from the sale or sharing of their personal information.

[Reference Link](https://w3c.github.io/gpc/)
#### b) Which of the following browsers support Global Privacy Control (GPC)? (Select all that apply)
a. Google Chrome
b. Safari  
==c. Firefox==  $\textemdash$ GPC is off by default in normal browsing, but automatically turned on in incognito mode.
==d. DuckDuckGo Browser== $\textemdash$ GPC is enabled by default.
#### c) In what specific ways did Sephora’s data practices and disclosures violate the CCPA requirements? What governance or oversight gaps might have contributed to these violations?
Firstly, Sephora did not disclose to consumers that they were selling their personal information to third parties, but instead misled Californian consumers saying that no such sales have occurred, even though it has provided 3rd parties to access to customers' data in exchange for services from those entities that benefit its own business and sales. In addition, it did not have valid service-provider contracts in place for each third party, violating the requirement under CCPA.

Sephora also did not provide consumers with an easily accessible data sale opt-out link and its website was not configured to detect or process any global privacy control signals that consumers' would otherwise have indicated their preferences through.

#### d) How did the California Attorney General’s Office identify and test Sephora’s non-compliance with CCPA?
It identified Sephora's non-compliance by monitoring traffic from third party advertising and analytics providers and then analysing how the traffic changed when GPC sent its "do not sell" signal, during an enforcement sweep.  It was determined during testing that the GPC signal was ignored on Sephora's site, no action was taken to block the transmission of personal information in when the consumer signalled so and data continued to flow to third party providers.
#### e) From a regulator’s perspective, how could RegTech tools be leveraged to more effectively monitor, detect, and regulate online merchants’ data collection and sharing practices?
Conduct regular audits and "compliance" sweeps if possible, like the above to detect offending organization's practices that abuse the data rights of consumers.

Encourage whistleblowing by employees and strengthen protection for insiders who use the whistleblowing means to flag wrongdoing within the company (i.e. abusing fair competition practices and abusing customers by making misleading statements and failing to inform them about personal information collected as well as seek consent for such collection).

#### Other relevant information
- Sephora failed to disclose to consumers that it was selling their personal information, even though they were required to under CCPA.
- Sephora failed to process use opt-out requests via Global Privacy Controls, violating CCPA and did not rectify the violations within the 30-day period.

- CCPA Enforcement action to warn businesses to stop selling consumer's personal information to third parties (including those signalled by GPC).
	- ensure companies respect their consumer's rights and process opt-out requests.
	- consumers have rights under CCPA to fight commercial surveillance.

- 3rd party trackers on Sephora's site can track the computer type of consumers, brands of products that they add to cart and their precise geographical location.
	- arrangement constituted to a sale of consumer information.

**Penalties**
- clarify online disclosures and privacy policy to make correct representation on data sales
- provide mechanisms to opt out from the sale of personal information
- align service provider agreements to CCPA requirements
- provide reports to AGO relating sale of personal information, status of service provider relationships and efforts to honour GPC

**Enforcement Measures**
- enforcement sweep of businesses operating loyalty programs in exchange for personal info w/o providing notice of financial incentive
- identify online advertising business whose privacy disclosures were not understandable to average consumer and include required info under CCPA
- data broker's don't sell my personal info link only worked on certain browsers


