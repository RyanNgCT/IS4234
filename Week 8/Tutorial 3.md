### Part I: Risk Management
#### 1. A risk owner should be identified for a specific technology risk.
*True.* Per 4.1.3 of MAS TRM.

> [!quote] MAS TRM Section 4.1.3
> The risk owner, who is accountable for ensuring proper risk treatment measures are implemented and enforced for a specific technology risk, **should be identified**.

#### 2. The risk management framework contains 3 components: risk identification, risk assessment, and risk treatment.
*False*. 4 components $\textemdash$ Risk Identification, Risk Assessment, Risk Treatment and Risk Monitoring, Review and Reporting (per Section 4.1.4).
- does not describe the risks in a complete manner (monitoring constitutes a more proactive approach).

#### 3. The likelihood * impact method can be used to prioritize the risks.
*True.* Per 4.3.2 of MAS TRM uses both likelihood and impact as factors for risk (but formula not explicit).
- classic approach across all kinds of contexts.
- start with estimation of how likely it is to occur and how severe the impact is $\implies$ organizations use different parameters for these.

> [!quote] MAS TRM Section 4.3.2
> To facilitate the prioritisation of technology risks, a set of criteria measuring and determining the likelihood and impact of the risk scenarios should be established.

#### 4. The FI should take insurance for every technology risk to reduce financial impact such as recovery and restitution costs.
*False*. Should take insurance for various insurable tech risks, not all.
- insuring for every technology is not feasible $\implies$ some of them don't even have an insurance product, so it does not make sense for MAS to have such a requirement.

> [!quote] MAS TRM Section 4.4.3
> The FI should take insurance cover for **various insurable technology risks** to reduce financial impact such as recovery and restitution costs.

#### 5. The FI should always adopt quantitative methods to measure and assess different technology risks.
*False.* Per Section 4.3.2 of MAS TRM. The TRM does not explicitly specify quantitative only and likelihood/impact can be measured using quantitative, qualitative or a mix of both.
- uncommon to have a standardized way for regulator to mandate one particular way to go about doing things $\implies$ each method has their own merits.
- Munich Re used a combination of quantitative and qualitative (for some risks that are harder to measure like strategic and geopolitical risk) $\implies$ measuring in terms of low/medium/high is sufficient for their own context.

> [!quote] MAS TRM Section 4.3.2
> To facilitate the prioritisation of technology risks, a set of criteria measuring and determining the likelihood and impact of the risk scenarios should be established.
### Part II: GDPR

#### 1. If an organization complies with all seven key data protection principles, it will inherently meet the data subject rights required under the GDPR.
*False*. Orgs must also facilitate and respond to requests for data access, rectification and erasure.
- orgs can closely follow data principles, but not all the rights are guaranteed (i.e. right to be forgotten / right to erasure) $\implies$ there is no guarantee
- when it comes to PDPA, PDPC does not mandate that we provide the right to delete.

#### 2. The GDPR does not apply to visitors temporarily staying in the EU.
*False.* It applies to processing activity connected to persons on the territory of the Union.
- GDPR is friendly to consumers (human-centric). Visitors can ask for compensation if their data has been leaked in the time that they are there.

> [!quote] Abstract from Section 2a of Guidelines 3/2028
> ... location of the data subject in the territory of the Union is a **determining factor** for the application ...

#### 3. Any online collection or analysis of personal data of individuals in the EU would count as "monitoring the behaviour of data subjects in the EU".
*False,* per Section 2c of Guidelines 3/2028 on territorial scope of GDPR (pg. 20).
- rulings from the AP in the Clearview AI case shows how GDPR is applied.
- context and purpose of the data collection matters.

> [!quote] Abstract from Section 2c of Guidelines 3/2028; AP Ruling page 12
> The EDPB does not consider that any online collection or analysis of personal data of individuals in the EU would **automatically count as** “monitoring”.

### Part III: Clearview AI structured questions
#### Q1. Clearview AI’s image repository collects photos that are set to private on public social media platforms.

*False*, only claims to collect publicly-available photos from social media. Also can only collect the profile photo (one only) and name for private profiles.

![tut3-part3-q1a|450](../assets/tut3-part3-q1a.png)

> [!quote] Section 1.8 of AP's Decision on Clearview AI
> Clearview built a database consisting of over 30 billion photos (hereinafter: the database). The photos in the database originate from publicly accessible internet sources, including social media platforms, personal and professional websites, news articles, mug shots and American public databases containing information about convicted persons.

> [!quote] Section 1.10 of AP's Decision on Clearview AI
> Furthermore, Clearview's crawler has the same access rights as any other visitor of the same web page. This means for instance that a social media profile that is accessible to friends only cannot be visited and recorded by Clearview. In this context, the AP notes it is n*ot unusual for the data subject’s profile photo* and corresponding name to be *visible* even in case of a private social media profile.

#### Q2. How could the Dutch Supervisory Authority (DSA) conclude that Clearview was collecting and processing the personal data of Dutch citizens in its database?
The Dutch Supervisory Authority AP received a tip-off from a data subject who has submitted an access request to Clearview. Clearview responded to the request before deciding that they would no longer entertain new requests from EU citizens.

The response that Clearview provided included images of the the data subject, which originated from websites with the `.nl` TLD, proving that Clearview was collecting and processing the personal data (i.e. photos) of Dutch citizens.

- Clearview scrapes billions of photographs.
#### Q3. Under GDPR, can scraping “public” data still be considered unlawful processing? Why or why not?
Yes, can be considered as unlawful $\textemdash$ refer to any of the 6 lawful bases (there is no legal grounding).
- no consent, no contract
- no legal obligation
- not a vital interest or public task
- illegitimate in nature

It could be considered unlawful processing if it contains personal data. However, the purpose and intent of use/processing of the scraped "public" data matter and will need to be carefully examined to determine whether it constitutes unlawful processing under GDPR.
#### Q4. Data-protection authorities in Italy, Greece, France, the United Kingdom and the Netherlands have issued fines against Clearview AI. France subsequently imposed an additional €5.2 million penalty for non-compliance. Has Clearview AI paid any of these fines? How can EU data-protection authorities enforce the GDPR against a non-EU company such as Clearview AI?

No, it has not paid any of the fines for non-compliance, as it has disregarded EU decisions and lacks an EU establishment (and representative).

GDPR can be enforced against a non-EU company by leveraging cooperation with foreign governments for extraterritorial enforcement or regulatory action against offending companies. They can also leverage action lawsuits brought against the senior executives in the company in the country of establishment (which could have consequences lower than GDPR) banning users from accessing and using the offending company's goods and services (if these happen to be offered by the company).

- leverage treaties signed with foreign companies to do enforcement. Extraterritorial jurisdiction typically only occur for more high-profile cases, since their bandwidth is limited
- US government endorses Clearview AI's business model since they love conducting surveillance on their citizens.

Clearview AI does not want to penetrate into the EU market.
- Clearview's business model may not be great if they are only confined within the US market itself $\implies$ eventually need to scale to other markets to increase their revenue streams.
- Clearview has the incentive to sign more deals, but there could be scalability challenges