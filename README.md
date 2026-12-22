MASTER PROJECT BRIEF: THE GREEN SOVEREIGNTY PARADOX
India's Energy Security, Carbon Neutrality & Investment Opportunities

Purpose of this document: Consolidate the entire discussion into one reusable project brief containing the case study objectives, analytical requirements, selected datasets, downloadable links, dashboard outcomes, investment framework, reference projects and implementation strategy.

Scope: Data analytics, Power BI dashboards, financial analysis and strategic recommendations.

Excluded: Machine learning implementation, Python ML code and model-training tutorials.

1. CASE STUDY OVERVIEW
Title: The Green Sovereignty Paradox

Central problem:

India faces two competing priorities:

Energy Security: Ensuring sufficient, affordable and reliable energy to support economic growth, industrialization and increasing electricity demand.
Carbon Neutrality: Transitioning toward cleaner energy sources while pursuing its net-zero emissions target for 2070.

India must expand renewable energy infrastructure while maintaining a reliable electricity supply.

Core Business Question

Where should investors deploy capital in India's energy sector today to achieve attractive financial returns while strengthening energy security and supporting decarbonization?

Assessment Expectations

The assessment evaluates:

High-level data synthesis
Market research and analysis
Financial and investment reasoning
Strategic decision-making
Data storytelling
Executive communication
Actionable recommendations

The objective is not simply to develop dashboards. It is to transform market data into a convincing investment strategy.

2. FOUR CORE ASSESSMENT REQUIREMENTS
Pillar	Key Questions	Expected Outcome
1. Energy Security & Carbon Neutrality Audit	Can India's existing infrastructure support rising demand while reducing fossil fuel dependence?	Identify energy supply vulnerabilities, infrastructure gaps and decarbonization progress
2. Investment Roadmap	Which technologies offer the best opportunities: solar, wind, battery storage, green hydrogen or nuclear?	Compare investment attractiveness, ROI, scalability and economic feasibility
3. Competitive Landscape	Which Indian and international companies dominate the energy transition?	Evaluate market positioning, company investments, operational capacity and project pipelines
4. Feasibility & Risk Verdict	Where should capital be invested today?	Recommend investment priorities supported by financial, operational and strategic evidence
3. KEY STRATEGIC INSIGHTS
Insight 1: Renewable capacity does not equal renewable electricity generation

India can have substantial installed renewable capacity while continuing to depend on coal for actual electricity generation.

This happens because:

Solar generation depends on sunlight.
Wind generation depends on weather conditions.
Electricity demand continues after sunset.
Storage and transmission infrastructure remain essential.

Analytical implication: Compare installed capacity (MW/GW) and actual electricity generation (GWh/TWh) separately.

Insight 2: Energy independence is broader than electricity generation

Energy security also depends on:

Crude oil imports
Natural gas imports
Coal imports
Domestic fuel availability
Grid reliability
Electricity transmission
Energy storage

Analytical implication: Renewable electricity expansion alone cannot establish India's overall energy self-sufficiency.

Insight 3: The fastest-growing technology is not necessarily the best investment

A technology may demonstrate rapid capacity growth but generate unattractive financial returns.

Investment decisions must consider:

Capital expenditure
Operating expenditure
Electricity tariffs
Project lifetime
Financing costs
Capacity utilization
Regulatory risks
Revenue certainty

Analytical implication: Evaluate investment economics independently of capacity growth.

Insight 4: Energy storage and transmission are critical investment considerations

Additional solar and wind capacity may not deliver its full economic value without sufficient storage and transmission infrastructure.

Investment hypothesis: Integrated renewable generation, storage and grid infrastructure may offer stronger strategic value than evaluating generation assets independently.

This hypothesis must be tested against actual project economics.

Insight 5: The final assessment needs a clear investment verdict

A strong conclusion should answer:

Which technology should receive investment?
Why is it attractive?
What financial returns are achievable under stated assumptions?
What risks could undermine those returns?
What conditions would change the recommendation?
4. CONSOLIDATED DATASET INVENTORY

The following 15 sources were selected from the previously discussed government portals, Kaggle datasets, GitHub repositories and international data platforms.

They were selected to minimize overlapping datasets while retaining specialized information.

Important: This is a consolidated research shortlist, not a guarantee that all links provide directly downloadable, current CSV files. Some sources are report portals or studies requiring manual extraction. Exact columns, coverage and accessibility should be checked before ingestion.

Priority Definitions
⭐⭐⭐ Essential
⭐⭐ Recommended
⭐ Supplementary
A. Energy Security, Generation and Carbon Neutrality
#	Dataset Name	Source	Important Data / Columns	Download / Access Link	Priority
1	India Electricity Data	Ember	Year, Month, State, Energy Source, Generation (GWh), Installed Capacity (MW), CO₂ Emissions, Carbon Intensity	Download Dataset	⭐⭐⭐
2	India Power Grid: NLDC Daily PSP Reports	Kaggle	Date, State, Peak Demand, Energy Met, Energy Shortage, Generation by Source, Grid Conditions	Download Kaggle Dataset	⭐⭐⭐
3	Energy Statistics India	MoSPI, Government of India	Year, Energy Resource, Coal Production, Crude Oil, Natural Gas, Consumption, Imports, Exports, Energy Balances	Access Government Data	⭐⭐⭐
4	MNRE State-wise Renewable Energy Installed Capacity	Ministry of New and Renewable Energy	State, Solar Capacity, Wind Capacity, Biomass, Hydro Capacity, Reporting Period	Access Government Reports	⭐⭐
5	MNRE Non-Fossil Project Pipeline	MNRE	Technology, Operational Capacity, Under-Implementation Capacity, Tendered Capacity, PPA Status	Access MNRE Dataset	⭐⭐⭐
6	India Renewable Power Research	GitHub	Solar/Wind Capacity, Generation, Curtailment, Electricity Demand, Day-Ahead Prices, Real-Time Prices, Transmission Constraints	Access GitHub Repository	⭐⭐⭐
7	PPAC Petroleum Import/Export Data	Petroleum Planning & Analysis Cell	Month, Year, Crude Oil Imports, Petroleum Imports, Exports, Net Imports	Access PPAC Data	⭐⭐⭐
Recommended usage

Ember: Main electricity-generation and emissions dataset.

NLDC: Daily electricity demand, supply adequacy and reliability analysis.

MoSPI: National energy production, consumption and import dependence.

MNRE: Renewable infrastructure and future project pipeline.

Renewable Power Research: Market prices, renewable integration and grid constraints.

PPAC: Petroleum import dependence and national energy security.

B. Competitive Landscape and Infrastructure
#	Dataset Name	Source	Important Data / Columns	Download / Access Link	Priority
8	Global Integrated Power Tracker	Global Energy Monitor	Plant Name, Country, Location, Fuel Type, Capacity, Status, Owner, Commissioning Year	Download Dataset	⭐⭐⭐
9	Global Solar Power Tracker	Global Energy Monitor	Solar Project, Country, Capacity, Owner, Project Status, Location, Commissioning Year	Download Dataset	⭐⭐
10	India Power Plant Dashboard Dataset	GitHub	Power Plant, State, Fuel Type, Installed Capacity, Ownership, Location	Access GitHub Repository	⭐
11	Renewable Energy Dataset: India	GitHub	State, Year, Solar Capacity, Wind Capacity, Biomass, Hydro, Population, GSDP	Access GitHub Dataset	⭐⭐
Recommended usage

Global Integrated Power Tracker: Primary source for project ownership, operating capacity and infrastructure pipeline.

Global Solar Power Tracker: Additional solar-specific project information.

India Power Plant Dashboard: Supplementary reference for plant-level reporting.

Renewable Energy Dataset: State-wise renewable development relative to population and economic activity.

Data caution: The GitHub renewable dataset may include estimated values. Distinguish estimates from observed government data.

C. Investment Economics and Financial Feasibility
#	Dataset / Research Source	Platform	Important Information	Download / Access Link	Priority
12	IRENA Renewable Power Generation Costs	IRENA	Technology, Installed Cost, Capacity Factor, LCOE, Historical Cost Trends	Access Report and Data	⭐⭐⭐
13	Green Hydrogen Production Pathways for India	RMI	State, Hydrogen Production Costs, Renewable Electricity Costs, Transmission Charges, Policy Incentives	Access Research Study	⭐⭐⭐
14	Grid Stability and Energy Storage Requirements	Ministry of Power	Battery Storage Requirements, Pumped Storage Requirements, Capacity Targets, Investment Estimates	Download Government Report	⭐⭐⭐
15	State-wise Renewable Energy Potential	MoSPI	State, Solar Potential, Wind Potential, Biomass Potential, Hydro Potential	Download Excel	⭐⭐
Recommended usage

IRENA: Solar and wind investment cost benchmarks.

RMI: Green hydrogen project economics.

Ministry of Power: Battery and pumped-storage infrastructure requirements.

MoSPI Renewable Potential: Identify regions with substantial renewable development potential.

Important financial data limitation

These sources do not provide a complete, ready-made dataset of comparable project-level ROI, NPV and IRR across solar, wind, battery storage, green hydrogen and nuclear.

A separate financial model is required.

5. ADDITIONAL USEFUL DATASET LINKS

The following sources were identified earlier but are not included in the 15-source primary inventory because they overlap with selected datasets or serve mainly as supplementary references.

Dataset	Platform	Link	Reason to Retain as Reference
CEA Installed Capacity Reports	Government	Access Reports	Validate official installed capacity
CEA Renewable Generation Reports	Government	Access Reports	Validate renewable generation
National Power Portal	Government	Access Reports	Power generation and grid reporting
India Data Portal: Power	India Data Portal	Access Datasets	Additional power-sector CSV data
Daily Power Generation in India (2013–2023)	Kaggle	Download Dataset	Longer historical daily-generation coverage
Renewable Energy Generation in India 2022–23	Kaggle	Download Dataset	Beginner-friendly renewable analysis
India Monthly Electricity Consumption (2019–2025)	Kaggle	Download Dataset	Monthly electricity consumption trends
India Renewable Energy Tracker	GitHub	Access Repository	Example of processing CEA data
India Power Generation	GitHub	Access Repository	Historical generation data processing
Ember India Yearly Electricity Data	Ember	Download CSV	Convenient annual electricity dataset

Recommendation: Use these sources for validation, missing historical periods or reference implementations rather than automatically merging their records with the primary datasets.

6. REQUIRED DATA FIELDS

For the analytical project, organize the information into six logical tables.

Table 1: Electricity Generation
Column	Description
Date / Year	Reporting period
State	Indian state or union territory
Energy_Source	Coal, solar, wind, hydro, nuclear, gas
Installed_Capacity_MW	Rated generating capacity
Electricity_Generation_GWh	Actual electricity generated
Renewable_Share_Percent	Renewable contribution
Carbon_Emissions	Associated emissions
Carbon_Intensity	Emissions per electricity unit
Table 2: Electricity Demand and Supply
Column	Description
Date	Reporting period
State	State or region
Electricity_Demand	Electricity required
Electricity_Supplied	Electricity delivered
Peak_Demand_MW	Maximum demand
Energy_Shortage	Unmet electricity requirement
Supply_Adequacy_Percent	Share of requirement supplied
Table 3: Energy Import Dependency
Column	Description
Year	Reporting period
Energy_Resource	Coal, crude oil, natural gas
Domestic_Production	Domestic output
Imports	Imported quantity
Exports	Exported quantity
Consumption	Domestic consumption
Import_Dependency	Share dependent on imports
Table 4: Investment Economics
Column	Description
Technology	Solar, wind, storage, hydrogen, nuclear
Project_Capacity	MW, MWh or tonnes/year as appropriate
Capital_Investment	Initial investment
Operating_Cost	Annual operating expenditure
Revenue	Expected annual revenue
Project_Lifetime	Operating life
Discount_Rate	Required return
NPV	Net present value
IRR	Internal rate of return
Payback_Period	Investment recovery period
LCOE	Levelized cost of electricity, where applicable

For hydrogen, use levelized cost of hydrogen rather than electricity LCOE.

For battery storage, evaluate storage-specific revenue and cost metrics.

Table 5: Competitive Landscape
Column	Description
Company	Company name
Technology	Energy technology
Installed_Capacity	Operational capacity
Pipeline_Capacity	Planned or under-construction capacity
Revenue	Company or segment revenue
Capital_Expenditure	Investment spending
Project_Status	Operational, under construction or planned
Ownership	Project ownership
Market_Share	Share of the relevant market
Table 6: Renewable Energy Potential
Column	Description
State	Indian state
Solar_Potential_MW	Estimated solar potential
Wind_Potential_MW	Estimated wind potential
Hydro_Potential_MW	Estimated hydro potential
Existing_Capacity_MW	Installed renewable capacity
Additional_Potential_MW	Estimated remaining development potential

Note: These are proposed analytical schemas. The downloaded files will have different column names and structures.

7. POWER BI DASHBOARD REQUIREMENTS

Develop one Power BI report with five pages.

Dashboard	Business Question	Recommended Visuals	Expected Outcome
1. Energy Security Audit	Can India reliably meet its electricity requirements?	Energy mix, generation trends, peak demand, supply shortages, import dependency	Identify energy security vulnerabilities
2. Carbon Neutrality Audit	Is India progressing toward decarbonization?	Renewable capacity growth, generation share, emissions trends, carbon intensity, state map	Evaluate transition progress
3. Investment Opportunity Analysis	Which energy technologies offer attractive investment returns?	Technology cost comparison, NPV, IRR, payback, risk-return scatter chart	Rank investment opportunities
4. Competitive Landscape	Which companies are positioned to benefit from energy transition investments?	Company capacity, project pipeline, market positioning, technology exposure	Identify market leaders and investment targets
5. Investment Feasibility & Risk	Where should capital be deployed?	Investment attractiveness matrix, risk assessment, scenario comparison, capital allocation	Deliver final investment recommendation
Suggested Power BI KPIs

Energy Security

Total Installed Capacity
Total Electricity Generation
Peak Electricity Demand
Electricity Supply Shortage
Fossil Fuel Import Dependency

Carbon Neutrality

Renewable Installed Capacity
Renewable Generation Share
Non-Fossil Capacity Share
CO₂ Emissions
Carbon Intensity
Renewable Capacity Growth Rate

Investment

Capital Expenditure
Operating Expenditure
NPV
IRR
Payback Period
LCOE

Competition

Company Operational Capacity
Company Project Pipeline
Technology-wise Capacity
Market Share
Planned Investments
8. INVESTMENT OPPORTUNITIES TO EVALUATE

Five technologies must be assessed.

Technology	Strategic Opportunity	Major Risks	Financial Evaluation
Solar	Scalable domestic electricity generation	Intermittency, tariffs, land and grid availability	NPV, IRR, LCOE
Wind	Diversification of renewable generation	Site quality, resource variability, execution delays	NPV, IRR, LCOE
Battery Energy Storage	Grid reliability and renewable integration	Degradation, financing and revenue uncertainty	NPV, IRR, storage economics
Green Hydrogen	Industrial decarbonization and potential import substitution	High production costs and uncertain offtake	NPV, IRR, levelized hydrogen cost
Nuclear	Reliable low-carbon electricity	High capital costs, long construction periods and regulatory constraints	NPV, IRR, LCOE
Initial Investment Hypothesis

Solar, wind and storage deserve priority in the near-term comparative analysis, while green hydrogen and nuclear should be evaluated as longer-term strategic opportunities.

This is a research hypothesis, not a verified investment ranking.

The final ranking must be supported by project-level economics and risk analysis.

9. FINANCIAL MODELING REQUIREMENTS
A. Return on Investment
ROI=Net ProfitInvestment×100ROI=\frac{Net\ Profit}{Investment}\times100
B. Net Present Value
NPV=∑t=1nCFt(1+r)t−Initial InvestmentNPV=\sum_{t=1}^{n}\frac{CF_t}{(1+r)^t}-Initial\ Investment

Where:

CFtCF_t = Cash flow during year tt
rr = Discount rate
nn = Project lifetime
C. Internal Rate of Return

IRR is the discount rate at which a project's NPV becomes zero.

D. Payback Period

Measures how long an investment takes to recover its initial cost.

E. Levelized Cost of Electricity

Measures the discounted lifetime cost of producing electricity per unit generated.

Required Financial Inputs
Project capacity
Initial investment
Annual operating costs
Expected generation or output
Tariffs or selling prices
Annual revenue
Project lifetime
Financing costs
Discount rate
Tax assumptions
Residual value, where applicable
Important Limitation

A ready-made financial dataset covering all technologies is unlikely to be available.

Use published project economics and clearly documented assumptions to build a comparable financial model in Excel or Python.

10. COMPETITIVE LANDSCAPE
Indian Companies to Analyze
Company	Areas to Investigate
Adani Green Energy	Renewable generation, operational capacity and development pipeline
Reliance Industries	Solar manufacturing, batteries and green hydrogen
Tata Power	Renewable generation, distribution and storage
NTPC / NTPC Green Energy	Conventional generation, renewable expansion and storage
JSW Energy	Renewable generation and energy storage
ReNew	Solar, wind and renewable project development
International Competition

Investigate international energy companies, investors, equipment suppliers and technology partners active in India.

Only classify a company as a current market participant after confirming its Indian projects or investments.

Additional Data Required

Company annual reports and investor presentations should provide:

Revenue
EBITDA
Capital expenditure
Debt
Installed capacity
Project pipeline
Technology exposure
Investment commitments
Partnerships
Primary Research Sources
Company annual reports
Investor presentations
Stock exchange disclosures
Global Energy Monitor
Government project announcements

Key analytical distinction: Announced investments, projects under construction and operational assets must be reported separately.

11. INVESTMENT RISK FRAMEWORK

A suggested investment scoring framework:

Factor	Illustrative Weight
Financial Attractiveness	30%
Energy Security Contribution	25%
Decarbonization Impact	20%
Scalability and Execution Feasibility	15%
Regulatory and Technology Risk	10%
Total	100%

These are proposed assessment weights, not empirically established market weights.

Risks to Evaluate
Electricity price volatility
Renewable intermittency
Battery degradation
Transmission constraints
Project construction delays
Regulatory changes
Financing costs
Technology maturity
Import dependency
Revenue and offtake uncertainty
Recommended Scenario Analysis

Evaluate investments under:

Base Case: Central cost and revenue assumptions.
Optimistic Case: Favorable costs, utilization and tariffs.
Pessimistic Case: Higher costs, delays or lower revenues.

Compare NPV, IRR and payback under all three scenarios.

12. DATA PREPARATION AND MODELING STRATEGY
Recommended Tools
Tool	Purpose
Python / pandas	Data cleaning and transformation
SQL / MySQL	Store and query structured datasets
Power BI	Dashboards, DAX and visual analysis
Excel	Investment financial modeling
PowerPoint	Executive presentation
Microsoft Copilot / ChatGPT	Research synthesis, report summarization and communication support
Data Preparation Steps
Download selected datasets.
Inspect available columns and historical coverage.
Remove duplicate records.
Standardize state names.
Standardize energy source categories.
Convert measurement units.
Align reporting periods.
Validate figures against official sources.
Create relationships between analytical tables.
Calculate KPIs and build dashboards.
Critical Data Quality Rules

Rule 1: Avoid double counting

Do not combine the same electricity-generation records from Ember, CEA and Kaggle as though they represent additional generation.

Rule 2: Keep units consistent

Capacity: MW or GW
Electricity generation: GWh or TWh
Energy consumption: PJ or equivalent
Storage energy capacity: MWh or GWh
Emissions: tonnes or MtCO₂

Rule 3: Align reporting periods

Daily, monthly, financial-year and calendar-year observations must be aligned before comparison.

Rule 4: Preserve data provenance

Maintain source name, reporting period, extraction date and original measurement units.

Rule 5: Distinguish actuals from estimates

Do not present modeled or synthetic figures as observed data.

Rule 6: Validate overlapping data

Use official CEA and MNRE reports to reconcile important electricity and renewable capacity figures.

13. REFERENCE GITHUB PROJECTS

These projects can be used for dashboard inspiration, data preparation and Power BI modeling.

Project	Main Focus	GitHub Link
ECOGRID: India Energy Analytics	Electricity consumption, renewable generation and infrastructure dashboards	View Project
India Renewable Energy Tracker	CEA data, SQL, Python and Power BI	View Project
India Power Plant Dashboard	Plant ownership, fuel types, capacity and geographical analysis	View Project
Renewable Energy Dashboard Power BI	Renewable generation and sustainability reporting	View Project
India Renewable Power Research	Renewable electricity markets, curtailment and transmission	View Project
Most Useful References

For dashboard development: ECOGRID.

For working with government datasets: India Renewable Energy Tracker.

For energy market and grid risk analysis: India Renewable Power Research.

14. RELEVANT YOUTUBE REFERENCES
A. Energy Market and Investment Understanding
Video	Main Topic	Link
Inside India's Race to Go Green	India's energy transition, coal dependence and renewable infrastructure	Watch
What About Storage? The Missing Piece in India's Energy Puzzle	Battery storage, renewable intermittency and grid reliability	Watch
Can India Pull Off the Biggest Energy Transition Ever?	Renewable infrastructure, manufacturing and execution challenges	Watch
Discussion on National Green Hydrogen Mission	Hydrogen policy, investment and industrial applications	Watch
B. Power BI Dashboard Tutorial
Tutorial	Purpose	Link
How I Built This Power BI Energy Dashboard to Track Renewable & Non-Renewable Energy	Energy mix visualization and dashboard development	Watch

These are supporting learning resources, not complete solutions to the assessment.

15. FINAL EXECUTIVE PRESENTATION STRUCTURE

Recommended presentation length: 10 slides.

Slide	Title	Key Message
1	Executive Summary	Present the central investment thesis
2	India's Energy Paradox	Explain the conflict between energy security and decarbonization
3	Energy Security Audit	Identify supply, demand and import vulnerabilities
4	Carbon Neutrality Progress	Evaluate renewable expansion and emissions trends
5	Investment Opportunities	Compare solar, wind, storage, hydrogen and nuclear
6	Competitive Landscape	Identify major companies and their strategic positioning
7	Financial Feasibility	Compare NPV, IRR, LCOE and payback
8	Investment Risks	Present operational, financial and regulatory risks
9	Investment Roadmap	Recommend investment priorities and timing
10	Final Investment Verdict	State where capital should be deployed and why
Presentation Principle

Each slide should answer a specific business question and deliver one clear insight.

Avoid presenting charts without explaining their implications.

16. PROJECT EXECUTION ROADMAP
Phase	Activity	Deliverable
Phase 1	Collect government, Ember, Kaggle and GitHub datasets	Raw dataset collection
Phase 2	Clean, standardize and reconcile datasets	Structured analytical data model
Phase 3	Analyze electricity generation, demand, imports and emissions	Energy security and carbon neutrality findings
Phase 4	Build financial models for energy technologies	ROI, NPV, IRR and cost comparison
Phase 5	Analyze company investments and project pipelines	Competitive landscape
Phase 6	Evaluate financial and operational risks	Risk and feasibility matrix
Phase 7	Develop five Power BI dashboard pages	Interactive analytical report
Phase 8	Synthesize findings and develop recommendations	Executive presentation
17. DATASET PRIORITIZATION: WHERE TO START

Although 15 sources have been shortlisted, the project should begin with the following 10 core sources.

Order	Dataset	Main Contribution
1	Ember India Electricity Data	Energy mix, generation, capacity and emissions
2	NLDC Daily PSP Reports	Electricity demand and supply reliability
3	MoSPI Energy Statistics India	National energy production and consumption
4	MNRE Non-Fossil Project Pipeline	Renewable infrastructure pipeline
5	India Renewable Power Research	Market prices and grid integration
6	PPAC Import/Export Data	Petroleum import dependency
7	Global Integrated Power Tracker	Company ownership and project infrastructure
8	IRENA Renewable Power Costs	Renewable investment economics
9	RMI Green Hydrogen Study	Hydrogen cost competitiveness
10	Ministry of Power Energy Storage Report	Battery and pumped-storage requirements

The remaining five sources should be added only when they contribute additional information.

18. OPEN RESEARCH GAPS

Before completing the assessment, the following information must still be obtained or validated.

Gap	Why It Matters	Recommended Source
Company financial performance	Evaluate competitive strength and financial viability	Annual reports and investor presentations
India-specific project costs	Estimate realistic investment requirements	CERC, SECI, company disclosures and project reports
Electricity tariffs	Estimate project revenue	CERC, SERCs, SECI and power purchase agreements
Nuclear project economics	Compare nuclear with other technologies	NPCIL, Department of Atomic Energy and project disclosures
Battery storage revenues	Evaluate BESS financial feasibility	SECI tenders, storage contracts and market-price data
Green hydrogen offtake	Assess commercial viability	Government tenders, industrial agreements and company disclosures
Financing assumptions	Calculate defensible NPV and IRR	Project financing disclosures and relevant financial benchmarks
International company participation	Identify foreign competitors and partnerships	Company announcements and project disclosures

Special attention: India-specific costs and tariffs should take priority over global averages when making actual investment recommendations.

19. FINAL PROJECT OUTCOMES

The completed assessment should deliver five outcomes.

Outcome 1: Energy Security Assessment

Explain whether India's current electricity infrastructure can support growing demand and identify major vulnerabilities.

Outcome 2: Carbon Neutrality Assessment

Evaluate renewable expansion, fossil fuel dependence and emissions trends.

Outcome 3: Investment Opportunity Ranking

Compare solar, wind, battery storage, green hydrogen and nuclear using financial and strategic criteria.

Outcome 4: Competitive Market Assessment

Identify leading companies, project pipelines, technology exposure and investment opportunities.

Outcome 5: Strategic Investment Recommendation

Deliver a data-backed recommendation explaining:

Where to invest
Why the opportunity is attractive
Expected returns under documented assumptions
Major risks
Investment timing
Conditions under which the recommendation would change
20. FINAL CONCLUSION AND PROJECT DIRECTION

The Green Sovereignty Paradox is primarily a strategic investment and market analysis project supported by data analytics.

The recommended approach is:

Historical energy data → Infrastructure and emissions analysis → Investment economics → Competitive analysis → Risk evaluation → Strategic capital allocation

Recommended Technology Stack
Python/pandas: Data cleaning and preparation
MySQL: Data storage and querying
Power BI: Five-page analytical dashboard
Excel/Python: Financial calculations and scenario modeling
PowerPoint: Executive investment presentation
Microsoft Copilot/ChatGPT: Summarizing research and communicating findings
Final Investment Hypothesis

India's energy transition creates investment opportunities not only in renewable electricity generation but also in the storage, transmission and supporting infrastructure needed to deliver reliable low-carbon energy. The most attractive capital allocation should be determined through technology-specific financial modeling, infrastructure gap analysis and risk-adjusted comparison.

This hypothesis should guide the research, but the final investment recommendation must emerge from the evidence.

Instructions for Continuing This Project in Another Chat

Use this document as the project context.

Project requirements:

Focus on India's energy security, carbon neutrality and investment opportunities.
Use the consolidated dataset inventory as the starting point.
Prioritize government and authoritative international data.
Avoid duplicate datasets and double counting.
Prefer downloadable CSV and Excel files.
Validate dataset columns, historical coverage and source reliability.
Build five Power BI dashboard pages.
Evaluate solar, wind, battery storage, green hydrogen and nuclear.
Include financial analysis using NPV, IRR, ROI and relevant levelized costs.
Assess major Indian and international energy companies.
Produce an evidence-based investment recommendation.
Structure the final output as an executive-level business case.
Do not include ML implementation unless explicitly requested.

Ultimate objective: Demonstrate the ability to transform complex energy-market data into clear, financially grounded and actionable investment recommendations for India's energy transition.


----------------------------------------------------------------------------------------------------------------
THE GREEN SOVEREIGNTY PARADOX
Master Dataset, Research & Tableau Reference Directory

Project: India's Energy Security, Carbon Neutrality & Strategic Investment Opportunities

Primary tools:

Tableau Desktop: Dashboards, visualizations, KPIs and executive storytelling
Tableau Prep Builder: Data cleaning, transformation, aggregation and combining datasets
Excel: Financial modeling and scenario analysis
Python / SQL: Optional supporting analysis and data processing
PowerPoint: Final executive presentation

Purpose: This directory can be copied into a GitHub README or another Copilot/ChatGPT conversation.

All URLs are displayed as complete, visible text, rather than hidden behind clickable labels.

1. Primary Datasets: Government and International Sources

These datasets form the foundation of the case study.

#	Dataset / Source	Significance and Required Information	URL	Priority
1	Ember: India Electricity Data	Primary dataset for electricity generation, installed capacity, renewable energy share, CO₂ emissions and carbon intensity. Contains national and state-level monthly/yearly data.	https://ember-energy.org/data/india-electricity-data/	Essential
2	Ember: Annual Electricity CSV	Tableau-friendly annual electricity data. Useful for historical energy mix and generation trend analysis.	https://files.ember-energy.org/public-downloads/india_yearly_full_release_long_format.csv	Essential
3	Ember: India Electricity Data Explorer	Interactive reference for comparing Indian states, energy technologies, electricity generation and emissions.	https://ember-energy.org/data/india-electricity-data-explorer/	Recommended
4	Ember: Indian States' Electricity Transition Tool	Compares Indian states using decarbonization, power-system readiness and market-enabler indicators. Particularly useful for identifying regional investment opportunities.	https://ember-energy.org/data/india-set-data-tool/	Essential
5	CEA: Installed Capacity Reports	Official government figures for installed electricity capacity by fuel type. Useful for validating Ember data.	https://cea.nic.in/reports/dashboardView?headingId=107&subHeadingId=1003&subSubHeadingId=10014&title=Installed%20Capacity&lang=en	Essential
6	CEA: Renewable Generation Reports	Official renewable electricity generation data for validating solar, wind and other renewable energy trends.	https://cea.nic.in/reports/dashboardView?headingId=107&subHeadingId=1003&subSubHeadingId=10068&title=Renewable%20Generation&lang=en	Recommended
7	National Power Portal	Electricity generation, power-station performance, demand and supply reports.	https://npp.gov.in/publishedReports	Essential
8	India Data Portal: Power	Electricity generation, installed capacity, coal stocks, transmission infrastructure and electricity demand. Useful for additional CSV-based analysis.	https://ckan.indiadataportal.com/dataset/power	Recommended
9	MoSPI: Energy Statistics India	National energy production, consumption, imports, exports and energy balances. Essential for measuring India's overall energy security.	https://mospi.gov.in/themes/product/60-energy-statistics	Essential
10	MNRE: State-wise Renewable Capacity	State-wise installed solar, wind, hydro and biomass capacity. Supports geographical investment analysis.	https://mnre.gov.in/documents/reports/state-wise-renewable-energy-installed-capacity-MTOyQjMtQWa?pageTitle=State-wise-Renewable-Energy-Installed-Capacity	Recommended
11	MNRE: Open Datasets	Renewable infrastructure, capacity additions and project pipeline information. Supports future investment opportunity analysis.	https://mnre.gov.in/documents/reports/mnre-open-dataset-2-QDNxQjMtQWa?pageTitle=MNRE-Open-Dataset	Essential
12	PPAC: Petroleum Import/Export Data	Crude oil and petroleum-product imports and exports. Essential for assessing fossil fuel import dependency.	https://ppac.gov.in/import-export?hl=en-IN	Essential
13	PPAC: Petroleum and Natural Gas Reports	Additional petroleum and natural gas statistics, including domestic production and import trends.	https://ppac.gov.in/archives/reports?page=1	Recommended

Source validation: Ember documents monthly and yearly electricity generation, capacity and emissions data for India's states and union territories. Its state transition tool additionally covers grid readiness and market-enabling factors.

Tableau Usage

Use these datasets primarily for:

Dashboard 1: Energy Security Audit

Energy mix
Electricity generation
Electricity demand
Peak demand
Energy shortages
Import dependency

Dashboard 2: Carbon Neutrality Audit

Renewable capacity growth
Renewable generation share
Carbon emissions
Carbon intensity
State-wise energy transition
2. Kaggle and GitHub Datasets

These sources are useful for obtaining analysis-ready CSV/Excel files and studying existing data preparation approaches.

#	Dataset / Repository	Significance	URL	Priority
14	India Power Grid: NLDC Daily PSP Reports	Daily electricity generation, peak demand, supply adequacy and grid conditions. Useful for operational reliability analysis.	https://www.kaggle.com/datasets/halcyonvector/india-power-grid-nldc-daily-psp-reports	Essential
15	Daily Power Generation in India (2013–2023)	Historical daily electricity generation and demand. Useful when longer historical coverage is required.	https://www.kaggle.com/datasets/krishnadaskv/daily-power-generation-in-india-2013-2023	Optional
16	India Monthly Electricity Consumption (2019–2025)	Monthly electricity consumption trends. Useful for examining seasonal demand patterns.	https://www.kaggle.com/datasets/rhtsingh/india-monthly-electricity-consumption-20192025	Recommended
17	Renewable Energy Generation in India 2022–23	State-wise renewable electricity generation. Suitable for introductory Tableau analysis.	https://www.kaggle.com/datasets/akulvaishnavi/renewable-energy-generation-in-india-2022-23	Optional
18	India Renewable Power Research	Renewable generation, curtailment, electricity market prices, demand and transmission constraints. Particularly useful for investment risk analysis.	https://github.com/insightLegion/india-renewable-power-research/blob/main/README.md	Essential
19	Renewable Energy Dataset: India	State-wise renewable capacity, population and GSDP. Useful for analyzing energy development relative to economic activity.	https://github.com/chrisjaimyantony/renewable-india-dataset	Recommended
20	India Power Generation	Historical electricity generation data and processing examples.	https://github.com/vanga/india-power-generation	Optional
Important

Datasets 14–20 should not automatically be combined with Ember or CEA data.

They may contain overlapping electricity-generation observations.

Use them when they provide:

Additional historical periods
More detailed demand information
Electricity market prices
Economic indicators
Operational grid information
3. Power Infrastructure and Competitive Landscape Datasets
#	Dataset / Source	Significance	URL	Priority
21	Global Integrated Power Tracker	Power plant capacity, ownership, fuel type, operational status, commissioning dates and development pipelines. Primary competitive landscape dataset.	https://globalenergymonitor.org/projects/global-integrated-power-tracker	Essential
22	Global Solar Power Tracker	Solar project ownership, capacity, development status and locations. Useful for analyzing solar investment competition.	https://globalenergymonitor.org/projects/global-solar-power-tracker	Recommended
23	Global Energy Monitor Data Library	Central access to coal, gas, solar, wind, nuclear and energy ownership datasets.	https://globalenergymonitor.org/download-data	Essential
24	India Power Plant Dashboard Dataset	Supplementary plant-level information, including fuel types, ownership, installed capacity and locations.	https://github.com/KALI-952/India_Power_Plant-dashboard	Optional
25	MoSPI: State-wise Renewable Energy Potential	State-wise solar, wind, biomass and hydro potential. Useful for identifying future renewable development opportunities.	https://api.mospi.gov.in/api/esankhyiki/file/download/datacatalogue/EnergyStatisticsIndia/2025/1.4.xlsx	Recommended

Global Energy Monitor's integrated tracker provides plant-level information across major electricity technologies, including ownership, capacity, status and location.

Tableau Usage

Dashboard 4: Competitive Landscape

Recommended visualizations:

Company-wise operational capacity
Company-wise project pipeline
Energy technology distribution
Geographical project locations
Operational versus planned projects
Domestic versus international company participation
Companies to Investigate
Adani Green Energy
Reliance Industries
Tata Power
NTPC / NTPC Green Energy
JSW Energy
ReNew
International energy developers and investors active in India

Company annual reports and investor presentations will still be required for financial comparisons.

4. Investment Economics and Risk Assessment Sources

These sources support the financial and strategic investment sections.

#	Source	Significance	URL	Priority
26	IRENA: Renewable Power Generation Costs	Solar and wind investment costs, capacity factors, LCOE and cost trends. Essential for financial comparisons.	https://testing.irena.org/Publications/2025/Jun/Renewable-Power-Generation-Costs-in-2024	Essential
27	RMI: Green Hydrogen Production Pathways for India	Hydrogen production economics, electricity costs, transmission charges and policy-related cost factors.	https://rmi.org/resources/green-hydrogen-production-pathways-for-india/	Essential
28	Ministry of Power: Energy Storage Requirements	Battery energy storage, pumped storage and grid infrastructure requirements. Supports storage investment analysis.	https://powermin.gov.in/static/uploads/2026/08/7f83c38e4fd2aceebc0b541f071a3a39.pdf	Essential
29	Ember: India Energy Overview	Country-level electricity mix, energy transition trends and strategic research.	https://ember-energy.org/countries-and-regions/india/	Recommended
30	Ember: Indian States' Electricity Transition 2026	State-level decarbonization, power-system readiness, regulatory and market-enabler analysis.	https://ember-energy.org/latest-insights/indian-states-electricity-transition-set-2026/	Recommended

The Ember state transition report evaluates 21 Indian states across decarbonization, power-system readiness and market enablers. It is particularly relevant to regional feasibility analysis.

Financial Metrics to Calculate
ROI
NPV
IRR
Payback period
LCOE
Capital expenditure
Operating expenditure
Revenue sensitivity

Note: These reports provide financial assumptions and benchmarks, not a complete ready-made ROI dataset.

5. Tableau-Specific Reference Projects

This section replaces Power BI references wherever suitable Tableau examples are available.

A. Priority Tableau Projects
#	Project	Tools	Significance	Repository / Dashboard URL
1	Climate & Renewable Energy Resources in India	Python, Tableau	India-focused analysis covering renewable generation, climate indicators, state comparisons and dashboards for 2019–2023. Includes datasets and an Excel file.	https://github.com/Manisha-20-Maderna/climate-renewable-energy-resources-india-dashboard
2	India's Renewable Energy Dashboard	Python, Tableau	State-wise renewable capacity, technology comparisons, historical growth and economic indicators. Includes CSV and notebook files.	https://github.com/sj-18-sys/India-s-renewable-energy
3	Plugging into the Future: Electricity Consumption in India	Tableau Desktop, Tableau Prep Builder	Particularly useful because it documents Tableau Prep and Tableau Desktop workflows using Indian electricity consumption data.	https://github.com/Arjunatwar/Plugging-into-the-Future
4	Renewable Energy Dashboard	Tableau Desktop	Includes a Tableau packaged workbook (.twbx) and Excel datasets covering renewable energy, consumption, investment and employment.	https://github.com/aggarwal-saksham/Renewable-Energy-Dashboard-main
5	Who Is Switching to Clean Power?	Tableau	Energy transition storytelling with an India-specific analysis. Includes Tableau-ready CSVs and a dashboard build guide.	https://github.com/Nseconds/tableau-energy-transition
6	Renewable Energy Analytics: End-to-End Pipeline	SQL, PostgreSQL, Tableau	Demonstrates integrating multiple energy datasets, financial cost analysis, SQL transformations and Tableau dashboards.	https://github.com/EleneKikalishvili/renewable-energy-analytics
7	PowerTrust Renewable Energy Dashboard	Tableau	Renewable project performance, electricity generation, CO₂ reduction and geographical comparisons. Includes a Tableau workbook.	https://github.com/FANXYBIN/D-Project2-PT-Renewable-Energy-Dashboard
Why these projects were selected

Project 1: Useful for designing India's renewable energy and carbon neutrality dashboards.

Project 2: Useful for state-wise renewable capacity analysis and preparing CSV data for Tableau.

Project 3: The strongest reference for your requested combination of Tableau Prep Builder + Tableau Desktop.

Project 4: Useful for understanding packaged Tableau workbooks and investment-related visualizations.

Project 5: Useful for presenting India's solar growth alongside continuing coal dependence.

Project 6: Particularly relevant to your assessment because it combines energy transition analysis with investment costs and structured data modeling.

Project 7: Useful for project-level renewable energy and carbon reduction reporting.

Recommendation: Prioritize projects 3, 5 and 6 for understanding data preparation, strategic storytelling and financial analysis.

These are reference implementations, not verified substitutes for the primary datasets.

6. Tableau Public Dashboard References

These are useful for studying dashboard layouts, visual interactions and data storytelling.

#	Dashboard	Significance	URL
1	IRENA Renewable Energy Balances	Country-wise renewable energy balances and international comparisons.	https://public.tableau.com/app/profile/irena.resource/viz/IRENAREsourceREBalances-CountryProfiles/Map
2	REN21 Renewable Energy Interactive Map	Geographic renewable energy indicators and country comparisons.	https://public.tableau.com/app/profile/ren21.data/viz/RenewablesInteractiveMap/CountryProfile
3	Renewable Energy Dashboard	Reference for renewable energy visualization and dashboard layout.	https://public.tableau.com/app/profile/tanisha.rao/viz/RenewableEnergyDashboard_16073677858320/RENEWABLEENERGYANDITSBRIGHTFUTURE
4	Renewable Energy Visualization	Additional Tableau Public dashboard design reference.	https://public.tableau.com/app/profile/maryna.milova/viz/shared/ZMK2D53P5

The IRENA and REN21 dashboards provide established examples of country-level renewable energy visualization.

7. Power BI Reference Projects Retained

The following projects remain useful because they contain India-focused energy datasets or analytical structures that can be recreated in Tableau.

#	Project	Significance	URL
1	ECOGRID: India Energy Analytics	India-specific electricity consumption, renewable generation and infrastructure analysis.	https://github.com/oviya-murali/ECOGRID
2	India Renewable Energy Tracker	CEA data processing, state-wise renewable capacity and generation analysis.	https://github.com/skshohaib11/india-renewable-energy-tracker
3	India Power Plant Dashboard	Plant ownership, fuel types, capacity and geographical analysis.	https://github.com/KALI-952/India_Power_Plant-dashboard
4	Renewable Energy Dashboard Power BI	Renewable generation, consumption and sustainability metrics.	https://github.com/Agnisri-M/Renewable_Energy_Dashboard_PowerBI

Usage: Refer to the analytical ideas, data structures and dashboard layouts. Recreate the relevant visuals in Tableau Desktop.

Power BI files (.pbix) cannot be opened directly as Tableau workbooks.

8. Tableau Prep Builder and Tableau Desktop Documentation

These resources are useful for implementing the project.

#	Resource	Significance	URL
1	Tableau Prep Builder: Getting Started	Beginner-friendly introduction to preparing and combining datasets.	https://help.tableau.com/current/prep/en-us/prep_get_started.htm
2	Tableau Prep: Clean and Shape Data	Cleaning fields, changing data types, pivoting, aggregating and transforming datasets.	https://help.tableau.com/current/prep/en-us/prep_clean.htm
3	Tableau Prep: Connect to Data	Connecting Tableau Prep to Excel, CSV, databases and other supported sources.	https://help.tableau.com/current/prep/en-us/prep_connect.htm
4	Tableau Prep: Overview	Understanding Tableau Prep workflows and integration with Tableau Desktop.	https://help.tableau.com/current/prep/en-us/prep_about.htm
5	Tableau Prep Documentation	Complete documentation covering joins, unions, cleaning, calculations and output flows.	https://help.tableau.com/current/prep/en-us/prep_welcome.htm

Tableau Prep supports operations such as filtering, renaming, pivoting, joining, unioning and aggregating data. Prepared data can then be used in Tableau Desktop.

9. YouTube References

These videos are retained for understanding India's energy transition and the investment challenges.

#	Video	Significance	URL
1	Inside India's Race to Go Green	India's energy transition, coal dependence and renewable infrastructure challenges.	https://www.youtube.com/watch?v=-fjbEfh9wpY
2	What About Storage? The Missing Piece in India's Energy Puzzle	Battery storage, grid reliability and renewable intermittency.	https://www.youtube.com/watch?v=N9szZFJAu_E
3	Can India Pull Off the Biggest Energy Transition Ever?	Renewable infrastructure, manufacturing and execution risks.	https://www.youtube.com/watch?v=UlYIFGbk4NM
4	Discussion on National Green Hydrogen Mission	Green hydrogen policy, industrial applications and investment opportunities.	https://www.youtube.com/watch?v=8SHJmIV92nc
5	Power BI Energy Dashboard Tutorial	General energy dashboard design reference; analytical concepts can be adapted to Tableau.	https://www.youtube.com/watch?v=jWT6Uj022N4

The final tutorial remains a Power BI reference because it provides a relevant energy dashboard example. It is not required for the Tableau workflow.

10. Recommended Tableau Project Architecture
Data Preparation: Tableau Prep Builder

Use Tableau Prep to prepare the datasets in five separate analytical groups.

Tableau Prep Flow	Input Sources	Transformations	Output
Flow 1: Energy Security	Ember, NLDC, MoSPI, PPAC	Standardize dates, energy sources, regions and measurement units	Energy security tables
Flow 2: Carbon Neutrality	Ember, MNRE, Renewable Potential	Standardize renewable technologies, aggregate by state/year and calculate relevant indicators	Carbon neutrality tables
Flow 3: Investment Economics	IRENA, RMI, Ministry of Power, Excel assumptions	Standardize technology categories, currencies, costs and scenarios	Investment comparison tables
Flow 4: Competitive Landscape	Global Energy Monitor, company disclosures	Standardize company names, project ownership and operating status	Company and project tables
Flow 5: Risk Assessment	NLDC, Renewable Power Research, investment assumptions	Prepare market prices, demand, curtailment and risk indicators	Risk analysis tables

Important: Do not directly join all datasets into one large table.

Keep separate fact tables where reporting periods, units or analytical granularity differ.

11. Tableau Desktop Dashboard Plan

Develop one Tableau workbook containing five dashboards.

Dashboard	Main Analysis	Suggested Visualizations	Dataset Sources
1. Energy Security Audit	Energy generation, demand, supply reliability and imports	KPI cards, energy mix, demand-supply trends, state maps	Ember, NLDC, MoSPI, PPAC
2. Carbon Neutrality Audit	Renewable growth, carbon emissions and transition progress	Line charts, stacked bars, target comparisons, maps	Ember, MNRE
3. Investment Opportunity Analysis	Solar, wind, storage, hydrogen and nuclear economics	NPV/IRR comparison, cost charts, scenario filters	IRENA, RMI, financial model
4. Competitive Landscape	Company ownership, capacity and development pipelines	Company rankings, technology exposure, geographical maps	Global Energy Monitor, company reports
5. Feasibility & Risk Verdict	Financial risks, operational constraints and investment priorities	Risk-return matrix, scenario analysis, investment ranking	Financial model, NLDC, grid research
Tableau Features to Prioritize
Dashboard filters
Parameters
Calculated fields
Level of Detail (LOD) expressions
Dashboard actions
Geographic maps
Tooltips
Reference lines
Scenario selectors
Tableau Stories for executive presentation
12. Final Dataset Selection: Avoiding Duplication

Not every listed source needs to be downloaded.

Use the following source hierarchy.

Analytical Requirement	Primary Dataset	Supporting / Validation Source
Electricity Generation	Ember India Electricity Data	CEA
Installed Capacity	Ember India Electricity Data	CEA / MNRE
Electricity Demand	NLDC Daily PSP	National Power Portal
Energy Import Dependency	MoSPI Energy Statistics	PPAC
Renewable Infrastructure	MNRE	Ember
Renewable Development Potential	MoSPI Renewable Potential	MNRE
Electricity Market Risks	India Renewable Power Research	NLDC
Company Ownership	Global Integrated Power Tracker	Company annual reports
Solar Project Pipeline	Global Integrated Power Tracker	Global Solar Power Tracker
Solar/Wind Investment Costs	IRENA	India-specific project disclosures
Green Hydrogen Economics	RMI	Government and company disclosures
Energy Storage Economics	Ministry of Power	Storage tenders and project disclosures
Data Quality Requirements
Avoid double-counting overlapping electricity records.
Standardize MW, GW, GWh and TWh.
Align daily, monthly, financial-year and calendar-year data.
Distinguish installed capacity from actual generation.
Separate operational projects from announced projects.
Identify estimated or modeled data.
Record the original data source and reporting period.
Use India-specific financial assumptions wherever available.
13. Final Deliverables
Deliverable	Tool	Expected Output
Cleaned and structured datasets	Tableau Prep Builder	Reusable data preparation flows
Energy Security Dashboard	Tableau Desktop	Energy supply, demand and import analysis
Carbon Neutrality Dashboard	Tableau Desktop	Renewable growth and emissions analysis
Investment Analysis Dashboard	Tableau Desktop	Technology costs and investment returns
Competitive Landscape Dashboard	Tableau Desktop	Company and project comparisons
Risk & Feasibility Dashboard	Tableau Desktop	Investment attractiveness and risks
Financial Model	Excel	NPV, IRR, ROI and scenario analysis
Executive Presentation	PowerPoint / Tableau Story	Final investment recommendation
Project Documentation	GitHub README	Data sources, methodology, findings and limitations
14. Recommended Starting Resources

For the most efficient execution, begin with these eight resources.

Order	Resource	Why Start Here?	URL
1	Ember India Electricity Data	Core electricity generation, capacity and emissions data	https://ember-energy.org/data/india-electricity-data/
2	NLDC Daily PSP Dataset	Demand, supply adequacy and operational reliability	https://www.kaggle.com/datasets/halcyonvector/india-power-grid-nldc-daily-psp-reports
3	MoSPI Energy Statistics	National energy security and import dependency	https://mospi.gov.in/themes/product/60-energy-statistics
4	Global Integrated Power Tracker	Competitive landscape and project ownership	https://globalenergymonitor.org/projects/global-integrated-power-tracker
5	IRENA Renewable Power Costs	Solar and wind financial modeling	https://testing.irena.org/Publications/2025/Jun/Renewable-Power-Generation-Costs-in-2024
6	RMI Green Hydrogen Study	Hydrogen investment feasibility	https://rmi.org/resources/green-hydrogen-production-pathways-for-india/
7	Plugging into the Future: Tableau Project	Reference for Tableau Prep and Desktop integration	https://github.com/Arjunatwar/Plugging-into-the-Future
8	Renewable Energy Analytics: Tableau Project	Reference for multi-dataset analysis and financial storytelling	https://github.com/EleneKikalishvili/renewable-energy-analytics
15. Project Context for Reusing in Another Chat

Case Study: The Green Sovereignty Paradox

Objective: Evaluate India's ability to achieve energy security while progressing toward carbon neutrality, and identify the most attractive investment opportunities in its energy sector.

Primary technology stack: Tableau Desktop, Tableau Prep Builder and Excel.

Supporting tools: Python, SQL and PowerPoint.

Core analysis:

Energy Security & Carbon Neutrality Audit
Investment Roadmap
Competitive Landscape
Feasibility & Risk Assessment

Technologies to evaluate:

Solar
Wind
Battery Energy Storage
Green Hydrogen
Nuclear

Companies to investigate:

Adani Green Energy
Reliance Industries
Tata Power
NTPC Green Energy
JSW Energy
ReNew
Relevant international energy companies

Required financial metrics:

ROI
NPV
IRR
Payback Period
LCOE
Capital Expenditure
Operating Expenditure

Expected deliverables:

Cleaned datasets
Tableau Prep workflows
Five Tableau dashboards
Investment financial model
Competitive landscape analysis
Risk assessment
Executive investment recommendation

Data handling instructions:

Prioritize authoritative government and international datasets.
Avoid duplicated observations.
Prefer downloadable CSV/Excel files.
Validate reporting periods and units.
Separate actual figures from estimates.
Use Tableau Prep for cleaning and combining data.
Use Tableau Desktop for reporting and storytelling.
Use Excel for financial modeling.
Preserve visible source URLs and document assumptions.

Final strategic question:

Which energy technologies and infrastructure segments should receive investment in India today to maximize financial attractiveness, energy security and sustainability?

Recommended Project Direction

Tableau Prep → Clean Analytical Datasets → Tableau Desktop Dashboards → Financial Feasibility Analysis → Investment Risk Assessment → Executive Recommendation

The final output should communicate a defensible investment decision, not merely display historical energy statistics.

README compatibility: The tables use standard Markdown with visible URLs, so the content can be copied into a README.md file or pasted into another chat. The URLs are intentionally not hidden behind Markdown link labels.

Scope note: Tableau-specific references have been prioritized wherever suitable projects were identified. The original Power BI references remain available as supplementary examples. Some dataset URLs lead to download portals or research reports rather than direct CSV files, and individual file availability should be checked before implementation.
