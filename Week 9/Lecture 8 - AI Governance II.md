## EU AI Act
> [!note] AI Act
> The AI Act is a European law on AI, which is the first law on AI by a major regulator.
> - came into force in 2024, but it is implemented in phases (until end 2031).

After end-2031, then it will be in full force.
- seven years implementation time
- i.e. Transparency Obligations $\textemdash$ Provided 2 years timeline to meet these obligations.
### Risk-based Approach
Follows a tier-based classification system:
- unacceptable risk $\textemdash$ not allowed
- high risk $\textemdash$ highly regulated
- limited risks but specific transparency obligations $\textemdash$ need to meet the regulations spelt out
- minimal risk $\textemdash$ unregulated
#### 1. Unacceptable Risk
- harmful AI-based exploitation of vulnerabilities $\textemdash$ use of voice to manipulate minors (i.e. inappropriate content)
	- dangerous ideas giving to children

- social scoring $\textemdash$ used to profile and score or rank citizens
	- affects decision-making for companies that determine credibility, level of service as a citizen, qualifications for loans etc.
	- fundamentally harms human rights.
	- emotional recognition, other than for medical and safety reasons

- AI systems that generate non-consensual sexually explicit and intimate content / CSAM
	- deepfaking technologies.

#### 2. High Risk
AI systems used in products under the EU's product safety legislation (i.e. life-critical systems).
- Aviation, cars, medical devices and lifts.

AI systems in 8 specific areas.
- biometric identification and categorization of natural persons (biometrics, facial recognition).
- management and operations of CII $\textemdash$ AI systems for power grid, water supply, food services etc.
	- if there is an availability impact, then this is an issue.

- assistance in legal interpretation and application of the law (i.e. Legal LLMs)
	- is a common context to apply GenAI to.
	- consequences are high on citizen side.
###### Additional Requirements
- risk management systems
- good data governance
- technical documentation and record keeping
- instructions for use
- human oversights
- ensure that systems are subject to conformity assessment
- register **high-risk AI systems** in EU database $\textemdash$ current requirement has been fully implemented yet.

#### 3. Limited AI Risk (Lighter Transparency Obligations)
Required by Dec 2026.
- to inform consumers that they are interacting with AI chatbots and deepfake engines $\implies$ must make it easy to tell as such.
##### Discussion: AI Voice Agents
JD.com's conversational AI does not currently need to meet transparency obligations.

Need to inform them via chat messages, digital watermarking etc.
- depends on the nature of the product

AssemblyAI is an example of an organization that needs to tell their consumers about AI usage in products.
- is a human centric design
#### 4. Limited AI Risk
Largely left as unregulated.

## EU AI Code of Practice for General Purpose AI
Requirements for GPAI model providers:
1. Technical documentation
2. Information and documentation to supply to downstream providers.
3. Policy to comply with **Copyright Directive**
4. Detailed Summary about the content used for training

This is better for consumers.

For free and open GPAI models, they just have to comply with requirements (3) and (4).

For GPAI models with systemic risks, they have more obligations $\implies$ more troublesome
- measured using the cumulative amount of computing power (i.e. $\gt 10^{25}$ flops).
	- threshold is quite arbitrary in nature $\implies$ benchmarked against GPT-5 (at the time when the CoP was created).
	- DeepSeek V4 Pro: $9.7 \times 10^{24}$ so no need to comply? $\implies$ points to a flaw in the legislation's design when it comes to more efficient models.
		- as long as the model is powerful enough, the committee can qualify whether it is of systemic risks.
		- take on a hybrid approach.

- need to demonstrate cybersecurity protection and arrangements

## US AI Regulation
Does not have a federal law to govern AI, but they have the National AI Initiative Act, 2020.
- US aims to be an AI R&D leader globally
- across different states, AI regulation varies.

California has lots of laws related to AI.
### Safe and Secure Innovation for Frontier AI Models Act (SB 1047)
Senate Bill intended to mitigate risks of catastrophic harms from AI models.
#### Application Scope
Regulation of AI developers.
- Cost $\gt \$100$ million to develop or Computing power $\gt 10^{26}$ flops
#### Discussion: California approving drafted bill SB 1047
Killswitch may not stop AI $\implies$ feasibility is not very reasonable.

Whether the threshold for regulating should be based on the cost and number of computations required to develop an AI model.
- not reasonable to set application scope in this way
	- should we based it on costs $\implies$ give public a false sense of security about controlling AI
	- instead should base it on risk management?

- applies stringent standards to most basic functionalities.
	- AI systems for CII systems could be excluded based on the Bill

May be too troublesome for AI firms to comply with.
- need to balance regulating AI for society while not driving away AI firms (maintaining economic sustainability).
### Transparency in Frontier AI Act (SB 53)
Revised bill still uses quantitative ways to quantify the models.
- obligations of companies dramatically decrease
- focus is on transparency issues, reporting mechanisms and whistleblowing protections.
### Adam's Law (SB 1119)
California's regulation framework for governing AI chatbots and children.
- Adam Raine ended his life after chatting with GPT. GPT model encouraged his suicidal thoughts and shared ways to end his life.
- not sure how much liability to allot to GPT.

Law set up to protect minors
#### Application Scope
- applies to companion AI applications that are open to minors.
#### Requirements
- Timely in-app crisis support: emphasis of privacy or notice sent to parents if $\exists$ credible threat of self-harm.
- mandatory independent audits of operator compliance.
### AI & Texas
Is more friendly to businesses.
- Firms moving away from California $\textemdash$ high regulatory environment and high taxes.
- has many utility companies, so electricity is somewhat cheaper there.
- Utah and Florida are laxed in AI regulation

## China AI Regulation
Promotes AI development, but impose strict controls on content control, algorithm filing, data governance, censorship and national security.
- less emphasis on transparency reporting and data copyright issues.
- emphasis on those aspects that are more aligned with national interests.
#### Discussion: Distillation Dispute
Sort of copy the model weights from US at a massive scale.
- anti-competition practices, reflects geo-tension in the AI race.


## ISO/IEC 42001: 2003 AI Management System
GPT and Claude models are certified with the ISO standard.