### Choice-based questions
#### 1. Under Singapore’s Model AI Governance Framework, which of the following rights is guaranteed to individuals?
a. The right to be informed of the use of AI  
b. The right to opt out of the use of AI  
c. The right to object to AI-based decisions  
==d. None of the above==

Voluntary framework, so the rights are not guaranteed.
- up to the company to decide the rights that they give to citizens, there is currently no law regulating this.
- different from PDPA, which talks about data rights guaranteed to individuals.

#### 2. Considering Clearview AI’s provision of facial-recognition technology, how would its AI system generally be classified under the EU AI Act?
==a. Unacceptable-risk AI system==  
b. High-risk AI system  
c. Limited-risk AI system subject to specific transparency obligations  
d. Minimal- or no-risk AI system

Facial recognition database for policing and law enforcement usage.
- this AI technology should be prohibited, since it involves compiling facial recognition database by untargeted scraping facial images from the Internet $\implies$ building of such tools is unacceptable. 
- tools can help law enforcement, but they are not a government agency.

#### 3. Which of the following AI projects would be classified as high-risk under the EU AI Act? (Select all that apply)
==a. Singapore Eye Lesion Analyser (SELENA+)==  
==b. Singapore ICA AI-powered Multi-Modal Biometrics System (MMBS) for border control==  
c. EmoSense, codeveloped by researchers from the National Institute of Education (NIE) and NTU, an AI-powered emotion-sensing platform designed to help educators better understand students’ learning experiences in real time $\implies$ cameras to capture student's expression.
d. AI system used exclusively for military purposes (e.g., autonomous weapon)

High-risk is allowed but go through stricter regulation and compliance, requiring registration.
- Eye Analyser is used within medical devices (they are the high-risk systems)
- Biometric System deals with the biometric identification and categorization of natural persons.
- for the emotional detection: if privacy-sensitive then one might mind $\implies$ debatable aspect
- military purpose is **outside of the EU AI regulation scope** (scope relates to general purpose, commercial AI models) $\implies$ do not have a say in this aspect.
	- unlikely to ban AI models in military equipment

[Source](https://artificialintelligenceact.eu/high-level-summary/)
#### 4. Considering the recent event where Perplexity and Getty Images signed a multi-year licensing deal to enhance AI-powered search visuals, which requirement from the EU AI Act is best reflected in this case?
a. Technical documentation
b. Security arrangements  
==c. Copyright protection==  
d. None of the above

Previously, there was no law relating to copyright law and GenAI models.
- companies have to make substantial effort to demonstrate compliance with copyright requirements.
- Perplexity are safe under copyright protections.

#### 5. Under the EU AI Act, what obligations must Mistral AI fulfil to make its Mistral 7B model available in the EU market? (Select all that apply)
a. Provide technical documentation, including details of the training and testing process as well as evaluation results  
b. Provide instructions for proper use  
==c. Provide a sufficiently detailed summary of the content used for model training==  
d. Publish the complete dataset used to train the model

Requirements are different (if they pose systemic risk or not and the **nature** of the model) 
- Mistral 7B is an open-source, open weight model $\implies$ by default, (A) and (B) are already available.
- provide a summary and not expected to disclose the complete dataset used
	- guarantees some transparency on model development
	- also can protect company's confidentiality 

#### 6. Which of the following AI systems will be required to comply with California’s “Adam’s Law”? (Select all that apply)
==a. Character AI==  
==b. Replika AI==  
==c. ChatGPT==  
d. Perplexity AI

Based on the nature and application.
- Adam's law regulates AI products that can serve as a companion AI and accessible to minors.

Perplexity AI is mainly about academic research, less likely as a companion model.
- difficulty in interpreting which models qualify, based on the criteria $\implies$ relates to enforcement challenge of Adam's Law.

Character AI filed for bankruptcy after lawsuits alleged its ties to teen's suicides.
- cannot really make a profit of children with low spending power
- compliance requirement is even more stringent $\implies$ Disney want to buy over assets such as the software tools.
#### 7. Assuming the relevant legal provisions are in effect, which of the following AI systems must undergo an independent third-party audit under the applicable law? (Select all that apply)
a. All high-risk AI systems in the EU  
==b. Companion AI chatbots made available to children in California==  
c. All voice-based AI agents in Singapore  
d. None of the above

Adam's Law is the strictest.

### California's changing approach to Frontier AI Regulations
#### 1. Compare the regulatory approaches of SB 1047 and SB 53. Which differences most plausibly explain the Governor’s different decisions? Support your answer with evidence.
SB 1047's metrics were based on the cost and number of computations required to develop the AI models, rather than the actual risks posed by then which could potentially give the Californian public a false sense of security about governing frontier models and discourage advancing the technology for the public good. Meanwhile, SB 53 extends the consideration of computation power and enhances California's current roadmap to regulate frontier AI models by balancing innovation with public safety.

**Summary**
- shift from rigid reliability to transparency reporting and self-disclosure.
	- SB 1047 emphasized on safety and compliance, while SB 53 emphasizes on the transparency reporting.
- requirements in cybersecurity protections and kill switch in SB 1047.
- no need for independent auditing in SB53, but present in SB 1047.
#### 2. To what extent did SB 53 address the concerns raised in the SB 1047 veto message? Which concerns remain?
It shifts the focus from regulating frontier AI models based on catastrophic risk with the potential to:
- cause death or serious injury to $\ge 50$ people or $\gt \text{USD} 1$ billion in damages.
- provide expert-level assistance in creating/releasing a CBNRE weapon
- autonomously commit major crimes or cyberattacks
- evade controls by humans

Two concerns that remain are:
- the bill's excessive burdens on AI companies and will contribute to a strict regulatory environment for the Californian state
- the bill's whistleblower provisions could backfire by setting too high a bar of protection, with the definition of "covered employee" could be quite narrow and limited.

[Source](https://ai-analytics.wharton.upenn.edu/wharton-accountable-ai-lab/sb-53-what-californias-new-ai-safety-law-means-for-developers/)

**Concerns**
False sense of security, if using a purely quantitative approach to regulate the frontier AI models.
- for the later legislation, they should not use a quantitative models to quantify who are frontier model developers.
- do not address concerns from the veto message shared by the public.

Even though there are merits in addressing transparency requirements, it does not address the concerns clearly.
- governor probably just gave up after one year.

#### 3. Does SB 53 strike a better balance between AI safety and innovation, or does it weaken necessary safeguards? Critically evaluate its likely effectiveness in addressing frontier AI risks.
SB 53 does strike a greater balance between AI safety and innovation by requiring incident reporting, whistleblower protections and limits the compliance burdens. 

However, it provides weaker safeguards as developers are largely able to define their own safety frameworks, with external audits not being mandatory. Revenue exemptions could exclude well-funded developers with high revenue excluded for requirements, even if the models they build pose significant risks. Thus, SB 53 lacks independent verification and enforceable responses.

**Effectiveness**
If frontier developer publishes Frontier AI framework, publishing transparency report, critical safety incident reporting mechanism and whistleblowing protections, the California state law cannot hold the AI models as liable.
- cannot accuse them for harm because they fulfil all the requirements (i.e. hacking of databases).
- Anthropic AI can identify a long-lasting vulnerability in platform and access it without a fee.

As long as we keep updating the requirement, they are free of obligations.

#### 4. If you could restore one provision from SB 1047 to SB 53, which would you choose, and why? Consider its benefits, costs and practical enforceability.
I would restore the compliance statements and third party audits, which is mandated by SB 1047. It requires AI model developers to submit compliance statements to the Attorney General and submit audit reports. This would strengthen regulatory oversight of the Californian government to verify that these companies actually follow through with their safety commits and make disclosures to the public more transparent.

The cost would involve audit fees, possible delays in development of AI models and time to meet the compliance requirements. Enforcement is possible through the requirement to submit audit reports and dish out penalties faulting companies if there are no audits conducted.

[Source 2](https://www.sciencespo.fr/public/chaire-numerique/en/2024/10/28/californias-sb1047-vs-eu-ai-act-a-comparative-analysis-of-ai-regulation/)

**Physical killswitch**
- must be a killswitch to terminate the AI model if it gets out of control and causes great harm $\implies$ physically kill it.

**Independent 3rd party audit**
- what frontier AI developers share cannot be actually verified, despite them being "transparent" $\implies$ have some concrete proof of one's claims.
- transparency frameworks are ambiguous and vague $\implies$ hard to verify.
#### 5. To what extent do the EU AI Act’s provisions on general-purpose AI models and California’s SB 53 converge? Identify their most significant differences and evaluate whether these differences materially affect AI safety and innovation.
The EU AI Act covers providers of general purpose AI models, while California's SB 53 places more safety and disclosure requirements on "Large frontier developers". Under the EU AI Act, all GPAI providers carry a set of baseline transparency duties, while a subset of them carrying "systemic risk" are subject to additional requirements.

For the EU AI Act, the "systemic risk" label is attached when training compute exceeds $10^{25}$ flops or when designated by the European Commission on other grounds other than this numeric threshold. Meanwhile, SB 53 defines thresholds for a foundational model as having training compute exceeding $10^{26}$ and large frontier model developer having gross revenues of over $500 million in the preceding calendar year.

- EU AI Act is stricter, covers all AI developers regardless of size (scope is definitely broader).
- EU AI Act also has stricter requirements for frontier models (emphasis on safety usage).
	- Easier to do work in California, harder in the EU
	- For consumer, it might make more sense to go with EU approach if they value.
