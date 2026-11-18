# Immigration to Canada, 2000–2013: Dashboard Analysis by Junior Owusu Ansah

# Overview
The Power BI dashboard monitors immigration to Canada from various countries around the world from 2000 to 2013. 
During these 14 years, Canada has accepted 6.92 million immigrants totaling approximately 494,400 per year. 
By year, by continent of origin, and by country, the data is segmented, and there are interactive filters 
(continent and country) on the dashboard for drill-down analysis.

# Year-by-Year Trend
The total number of immigrants annually ranged between 440,000 and 560,000, and has varied little over the years:


<img width="980" height="747" alt="image" src="https://github.com/user-attachments/assets/1f0f015e-374f-4998-873b-8ab229fef04e" />




# Some significant findings about the trend:
• Peak year is in 2010, when 561,374 immigrants were received, the most of any year in the data series. 
• Lowest year: 2003, with 442,698 immigrants, following a dip after the 2001 high (501,272). 
• Overall growth: intake rose from 454,910 in 2000 to 518,042 in 2013 — an increase of about 63,100 people, 
  or +13.9% over the period, despite the mid-decade dips. 
  
The series exhibits an up-and-down trend (sawtooth) rather than a smooth trend: up to 2001, down through 2003,
up to a mid-decade peak in 2005, down to 2006–2008, up strongest in 2009–2010, and leveling off in 2011-2013 at 500,000-520,000.


# Sorting data by continent of origin
The horizontal bar chart on the dashboard, “number of immigrants by continent”, shows the number of immigrants from 
each continent in a consistent rank for all years shown:

1.	Asia was by far the biggest source of immigration to Canada from 2000 to 2013, with more immigrants than any other continent.

2.	A distinctly secondary tier: Europe and Africa, and Latin America, not much behind Asia but significantly in front of the others, and the three continents, within reasonable limits of scale.

3.	Northern America — smaller contributor than Europe/Africa/Latin America.

4.	Oceania — negligible, almost zero bars in all years displayed.

This ranking has not changed over the years shown (2001, 2004, 2011, 2012, 2013), and Asia's dominance as a source region was not a short-term phenomenon.

# Country-Level View
The source countries are represented in a separate panel arranged as a mosaic of individual source countries, 
alphanumerically listed (Afghanistan, Albania, Algeria, and so on) and filterable, allowing the user to select any one of the contributions. 
A "drop down of each country under continent" control allows a more granular analysis of the data, as can be viewed hierarchically: 
by continent and then by country.

# Data Quality Note
As to the value, both visuals, "Total immigrants by continent" and "continent based in Canada", 
show the value as 6.92M (14.29%) for each continent including "World" as a separate continent. 
This means that the 14.29% is actually 1/7 (because there are 7 visuals displayed), and the 6.92M is 
the unfiltered grand total and not a sum of the continent as this is most likely a filter-context or 
measure error in the underlying DAX (e.g., the measure is using ALL () instead of taking into account the filter of the continent). 
The bar chart and line chart, however, do an excellent job of displaying differentiated values by continent. 
This needs to be addressed prior to use of the donut and column visuals for reporting since the actual distribution is not represented as 
it should be Asia's real share is significantly higher than 14%, and Oceania's is significantly lower.


# Summary
From 2000 to 2013, Canada took in about 6.92 million immigrants, with the level of immigration increasing generally over the 
decade (+13.9%) though showing some variation from year to year, reaching a peak of 561,374 in 2010. 
Asia continued to be the leading source continent for the whole period, with Europe, Africa, and Latin America being in the middle,
and Northern America and Oceania being comparatively small contributors. The dashboard will also be able to drill down further to the country’s level, 
but two of the summary visuals (the donut chart and column chart) currently have a measure error that should be corrected to accurately represent the share of each continent.

