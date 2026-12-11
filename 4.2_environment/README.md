# REPORT — Environmental Impacts of Data Centres & Digital Platforms

**Selected Entities:**
* **Data-centre operator:** Google
* **Digital platform:** Netflix

---

## 1) Executive summary

While Google reduced its operational (Scope 1 and market-based Scope 2) emissions by 2% in 2025 through clean energy procurement and high facility efficiency, rapid AI infrastructure expansion drove a 37% surge in electricity load, a 25% rise in supply-chain (Scope 3) emissions, and a 34% increase in water consumption [1, 2]. For Netflix, video streaming accounts for a smaller share of its corporate carbon footprint than film and series production, with location-based Scope 2 emissions driven primarily by studio operations and offices while cloud streaming runs on AWS and its Open Connect CDN [3, 4].

* **Most impactful improvement for Google:** Expand site-level Water Usage Effectiveness (WUE) disclosures and accelerate closed-loop/air-cooled deployments in water-stressed regions, directly mitigating local watershed strain and peak-day water spikes [1, 2].
* **Most impactful improvement for Netflix:** Implement carbon-aware batch scheduling and region selection for non-urgent cloud workloads (such as video transcoding and catalog analytics), lowering physical grid emissions without affecting viewer playback quality [4, 5].

---

## 2) Case A — Data‑centre operator: Google

### 2.1 What they report (energy, carbon by scope, water)
* **Total Carbon Footprint:** Google reported an "ambition-based" total carbon footprint (Scope 1, market-based Scope 2, and Scope 3) of approximately 14.5 million $\text{tCO}_2\text{e}$ in 2025—an 18% year-over-year increase and 81% above its 2019 baseline, largely due to AI hardware and data-centre construction [1, 6].
* **Scope 1 & Scope 2 Emissions:** In 2025, direct Scope 1 emissions were 86,000 $\text{tCO}_2\text{e}$ [7]. Scope 2 emissions stood at 2,815,000 $\text{tCO}_2\text{e}$ on a market-based basis, compared to 15,148,700 $\text{tCO}_2\text{e}$ on a location-based basis—a 5.4x gap reflecting contractual renewable energy matching versus physical grid intensity [1, 8].
* **Scope 3 Emissions:** Supply-chain emissions grew 25% in 2025 to represent nearly 80% of Google's total footprint, driven by embodied carbon in servers, chips, and facility construction in grids undersupplied with clean energy [1, 6].
* **Energy Efficiency & Clean Power:** Total electricity load increased 37% in 2025, tempered by a fleet-wide average Power Usage Effectiveness (PUE) of 1.09 (using 83% less overhead energy than the industry average) and contracts for over 12 GW of net-new clean energy signed in 2025 [1].
* **Water Consumption & Stewardship:** Total freshwater consumption across data centres and offices rose 34% in 2025 to 10.9 billion gallons [2]. Google replenished roughly 7.7 billion gallons (78% of its 2025 freshwater consumption) across 165 watershed projects toward its goal of 120% replenishment by 2030, though it does not publish facility-level WUE [1, 2].

### 2.2 LB vs MB in practice
Location-based (LB) emissions measure the physical greenhouse gas intensity of the regional electricity grid where energy is actually consumed (in $\text{gCO}_2\text{e/kWh}$), whereas market-based (MB) emissions reflect contractual instruments such as Power Purchase Agreements (PPAs) and Renewable Energy Certificates (RECs) [5, 9]. Because MB accounting allows clean-energy certificates to zero out annual totals on paper even when fossil-fuel plants are ramping up locally to meet real-time demand, LB intensity is the correct signal for engineering decisions regarding *where* (region) and *when* (time of day) to run compute workloads [5]. Google’s **Cloud Carbon Footprint** tool provides dual reporting—combining hourly grid emission factors for LB metrics with annual factors and clean-energy allocations for MB metrics—allowing cloud engineers to identify high-carbon regions and idle projects for physical emissions reductions [5, 9].

### 2.3 Risks & trade‑offs (grid & water)
Siting data centres near major population hubs reduces network latency for real-time applications, but these urban grids are frequently constrained and carbon-intensive, creating a direct trade-off between low latency and low LB emissions [1, 5]. Furthermore, cooling high-density AI racks forces a trade-off between energy and water: evaporative cooling towers are highly energy-efficient and keep PUE low, yet they evaporate large volumes of water—with hyperscale facilities capable of consuming 1 to 5 million gallons per day during peak summer heatwaves, straining local municipal supplies in water-stressed watersheds [2, 10, 11]. Conversely, dry air-cooled or closed-loop systems eliminate on-site evaporative water spikes (improving WUE) but require higher fan and compressor electricity, increasing PUE and indirect Scope 2 emissions [10, 11].

---

## 3) Case B — Digital platform: Netflix

### 3.1 What’s public (policies, metrics)
* **Climate Targets:** Netflix’s Science Based Targets initiative (SBTi)-validated goals commit to a 46% absolute reduction in Scope 1 and 2 emissions by 2030 (from a 2019 baseline) and a 55% intensity reduction in Scope 3 emissions per million dollars of value added [3].
* **Emissions Breakdown (Scopes 1, 2, and 3):** In its 2024 ESG disclosures, Netflix reported 50,488 $\text{tCO}_2\text{e}$ in Scope 1 emissions (primarily fuel from film and series production) and 0 $\text{tCO}_2\text{e}$ in market-based Scope 2 emissions via renewable electricity matching, compared to 26,594 $\text{tCO}_2\text{e}$ in location-based Scope 2 emissions [12]. Scope 3 emissions totaled 986,738 $\text{tCO}_2\text{e}$ market-based (1,234,936 $\text{tCO}_2\text{e}$ location-based), with corporate and production activities outweighing streaming delivery [3, 12].
* **Efficiency & Matching Strategy:** Netflix follows an "Optimize, Electrify, Decarbonize" framework—avoiding over 400,000 gallons of production fuel in 2025 through electric vehicles and mobile batteries—and matches remaining operational and value-chain emissions annually using retail energy attribute certificates (EACs) and verified carbon credits [3].

### 3.2 Operational realities & carbon‑aware opportunities
Netflix’s digital infrastructure splits into two distinct workloads: cloud computing on Amazon Web Services (AWS) for user recommendations, encoding, and analytics, and its proprietary **Open Connect** Content Delivery Network (CDN), which places flash-based storage appliances directly inside Internet Service Provider (ISP) networks to minimize transit energy [4]. While live video playback is latency-sensitive and cannot be delayed, video transcoding (encoding master files into multiple bitrates and resolutions) and catalog recommendation model training are heavy, delay-tolerant batch workloads [4, 13]. Netflix can reduce LB emissions without degrading user quality of experience (QoE) by time-shifting non-urgent transcoding jobs to midday solar or overnight wind peaks and routing batch analytics to low-carbon cloud regions (such as AWS’s hydro-powered Oregon region) [4, 5].

### 3.3 Water awareness
Netflix does not operate large-scale first-party hyperscale data centres, relying instead on AWS cloud regions and colocation facilities for Open Connect appliances [4]. Consequently, Netflix does not publish a standalone corporate water footprint or WUE metric in its ESG reports [3, 12]. However, because AWS data centres consume significant cooling water—disclosing 2.5 billion gallons of direct data-centre water use in 2025 across its fleet, alongside operations in water-stressed regions [2]—Netflix carries an indirect Scope 3 water footprint. To improve transparency, Netflix should require water-consumption allocations from its cloud and colocation providers and publish estimated annual water usage tied to its streaming and cloud compute workloads.

---

## 4) Two concrete recommendations

* **For Google (Data-centre operator):** Publish facility-level WUE alongside peak-day water withdrawal limits for every data centre operating in medium-to-high water-stress basins, and mandate closed-loop liquid or waterless cooling designs for all new AI cluster expansions breaking ground this year [2, 10]. Additionally, expand carbon-aware workload shifting across Google Cloud so batch compute customers can automatically pause or migrate non-urgent jobs during high-LB-intensity grid hours [1, 5].
* **For Netflix (Digital platform):** Configure AWS batch-processing pipelines to default to carbon-aware temporal and spatial scheduling, ensuring heavy multi-bitrate video encoding and recommendation retraining run during low-carbon grid windows (<150 $\text{gCO}_2\text{e/kWh}$) in low-intensity regions [4, 5]. Pair this with adaptive bitrate caps on small mobile screens to trim unnecessary data transfer without perceptual QoE loss, and disclose cloud-allocated Scope 3 water metrics in its next ESG report [2, 13].

---

## References

1. Google (2026). *Google 2026 Environmental Report*. [https://sustainability.google/files/google-2026-environmental-report.pdf](https://sustainability.google/files/google-2026-environmental-report.pdf)
2. Token Offset (2026). *How Many Gallons of Water Does AI Use? Per Prompt & Data Center Stats*. [https://tokenoffset.com/blog/ai-data-center-water-use](https://tokenoffset.com/blog/ai-data-center-water-use)
3. Netflix (2026). *Netflix 2025 Environmental, Social & Governance (ESG) Report*. [https://s22.q4cdn.com/959853165/files/doc_downloads/2026/6/2025-Netflix-Environmental-Social-Governance-Report.pdf](https://s22.q4cdn.com/959853165/files/doc_downloads/2026/6/2025-Netflix-Environmental-Social-Governance-Report.pdf)
4. Netflix Technology Blog (2015). *Netflix Streaming — More Energy Efficient than Breathing*. [https://netflixtechblog.com/netflix-streaming-more-energy-efficient-than-breathing-57658d47b9fd](https://netflixtechblog.com/netflix-streaming-more-energy-efficient-than-breathing-57658d47b9fd)
5. Google Cloud Documentation (2026). *Carbon Footprint reporting methodology*. [https://docs.cloud.google.com/carbon-footprint/docs/methodology](https://docs.cloud.google.com/carbon-footprint/docs/methodology)
6. CarbonCredits.com (2026). *Google’s Carbon Emissions Fall, But AI Makes Its Net-Zero “Moonshot” Goal Harder Than Ever*. [https://carboncredits.com/google-ai-emissions-net-zero-environmental-report-2026/](https://carboncredits.com/google-ai-emissions-net-zero-environmental-report-2026/)
7. OpenButterfly (2026). *Google (Alphabet Inc.): energy, emissions and water*. [https://openbutterfly.com/data/google](https://openbutterfly.com/data/google)
8. Fello AI (2026). *AI Carbon Footprint: Per Prompt, Image, Video and Model*. [https://felloai.com/ai-carbon-footprint/](https://felloai.com/ai-carbon-footprint/)
9. Google Cloud (2026). *Carbon Footprint | Google Cloud*. [https://cloud.google.com/carbon-footprint](https://cloud.google.com/carbon-footprint)
10. AKCP (2026). *The Data Center Water Footprint: 2026 AI Impact & Statistics*. [https://www.akcp.com/2026/08/17/truth-about-data-water-footprint-of-data-centers/](https://www.akcp.com/2026/08/17/truth-about-data-water-footprint-of-data-centers/)
11. FWPCOA / KETOS (2026). *Myths vs. Reality: Data Centers And Water Usage*. [https://www.fwpcoa.org/content.aspx?page_id=5&club_id=859275&item_id=130961](https://www.fwpcoa.org/content.aspx?page_id=5&club_id=859275&item_id=130961)
12. Netflix (2025). *2024 Netflix Environmental Social Governance Report*. [https://s22.q4cdn.com/959853165/files/doc_downloads/2025/6/2024-Netflix-Environmental-Social-Governance-Report.pdf](https://s22.q4cdn.com/959853165/files/doc_downloads/2025/6/2024-Netflix-Environmental-Social-Governance-Report.pdf)
13. Netflix Newsroom (2023). *Energy Efficiency in Streaming: Innovation Reaping Rewards*. [https://about.netflix.com/news/energy-efficiency-in-streaming](https://about.netflix.com/news/energy-efficiency-in-streaming)

---

## Appendix

### Data extraction notes
* **Google figures:** Extracted from Google’s *2026 Environmental Report* (covering FY2025 operational data) [1] and verified against third-party breakdowns of its Scope 2 dual-reporting tables [7, 8] and water consumption disclosures [2]. The location-based to market-based ratio ($15,148,700 / 2,815,000 \approx 5.38\text{x}$) is computed directly from disclosed Scope 2 totals [8].
* **Netflix figures:** Extracted from Netflix’s *2024 ESG Report* (covering FY2024 audited GHG inventories) [12] and *2025 ESG Report* (covering FY2025 targets, OED framework, and fuel avoidance) [3].

### Glossary
* **Location-based (LB):** A method of calculating Scope 2 electricity emissions using the average physical carbon intensity ($\text{gCO}_2\text{e/kWh}$) of the regional power grid where consumption occurs [5].
* **Market-based (MB):** A method of calculating Scope 2 emissions that reflects the specific electricity contracts, PPAs, or Renewable Energy Certificates (RECs) purchased by an organization [5, 12].
* **Water Usage Effectiveness (WUE):** A sustainability metric measuring annual site water usage (in liters) divided by total IT equipment energy consumption (in kWh) [2].
* **Scope 1 / 2 / 3:** GHG Protocol categories covering direct on-site fuel/refrigerant emissions (Scope 1), indirect emissions from purchased electricity (Scope 2), and upstream/downstream value-chain emissions such as hardware manufacturing and construction (Scope 3) [1, 5].
