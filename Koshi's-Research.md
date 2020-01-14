## Dataset of Boston Transportation: MASSACHUSETTS VEHICLE CENSUS
https://www.mapc.org/learn/data/
* We can find the number of vehicles in Boston, CO2 Emission in 2014 4th quarter. 
* We can find municipality level summary(https://mapc-org.sharefile.com/d-s32d7ffdf5514fca9). However, this data doesn’t have location id and Boston district level data. 
* By using the initial 5 digits in “bg10_id” in census block, we can extract location data with country level. (https://mapc-org.sharefile.com/d-se16c6ec6b0442b28)
* Anonymized Record Level Microdata includes vehicle level data(https://mapc-org.sharefile.com/d-s868ce1fbaf849f58). We can check the “trans_mavc_public_microdata.csv” file by below command after download.
* unzip -p trans_mavc_public_microdata.zip trans_mavc_public_microdata.csv | head -150

## Global EV Outlook 2019
https://www.iea.org/reports/global-ev-outlook-2019
* the EV30@30 Scenario: set the collective aspirational goal for all EVI members of a 30% market share for electric vehicles in the total of all vehicles by 2030.
* Under the EV30@30 Scenario, EV sales reach 44 million vehicles per year by 2030.
* Electric vehicles reduce WTW GHG emissions by half from an equivalent ICE fleet in 2030, offsetting 540 Mt CO2-eq in the EV30@30 Scenario.

## Environmental return
* We can hypothetically estimate future CO2 reduction in Boston
* CO2 emission in Boston (2014 Census) × assumption of expected avoidable CO2 emission (use same ratio of EV30@30: -6% in 2030)
_*** Data fils as of Jan. 14th https://drive.google.com/file/d/150wM6a6H7u7l4Vwq4WYfS7HP4WZ19jnL/view?usp=sharing**_

Notes:
* We may visualize the transition of reduced amount in Boston (Similar to figure 3.9 or other types of visualization)
* Mapping the assumed reduction in Boston area may beyond the scope of this J-term course because we need to create visualization code by ourselves.
* Creating a map in Massachusetts seems feasible since there’s a dataset with municipality index and a template of map(http://bl.ocks.org/michaschwab/411cbbd398e9b74e297f4aecf0410f70)
 
## Economic return
* We can hypothetically estimate future EVs units sales
* Number of vehicles in Boston (2014 Census) × assumption global growth rate (30% of vehicles changes into EVs)

Notes:
* We may Visualize the transition of future EVs sales
* I cannot find how to estimate the market size of EVs. Since it contains related industries (e.g., battery and grid) and job opportunities differ from cities, the estimation seems to be difficult. 
 
### Other references
The global electric-vehicle market is amped up and on the rise
https://www.mckinsey.com/industries/automotive-and-assembly/our-insights/the-global-electric-vehicle-market-is-amped-up-and-on-the-rise
Under the current growth trajectory, EV producers could almost quadruple that achievement by 2020, moving 4.5 million units, around 5 percent of the overall global light-vehicle market.

https://www.alliedmarketresearch.com/electric-vehicle-market
The global electric vehicle market size was valued at $118,864.5 million in 2017, and is projected to reach $567,299.8 million by 2025, growing at a CAGR of 22.3% from 2018 to 2025.

Electric Vehicles Are a Multibillion-Dollar Opportunity for Utilities
https://www.bcg.com/publications/2019/electric-vehicles-multibillion-dollar-opportunity-utilities.aspx
Assuming that EV adoption ramps up as outlined above, these three opportunities could create an additional $3 billion to $10 billion in value through 2030 for an average utility with 2 million to 3 million customers.