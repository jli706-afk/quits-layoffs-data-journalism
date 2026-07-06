# The worst month for American layoffs in 48 years wasn't even close.

Throughout the 50 years, what period of time saw the highest amounts of layoffs and quitting? One may turn to recessions or market downturns like the dot com bubble or the housing crisis in 2008. However, one virus in April 2020 saw the highest spike for layoffs in nearly five decades of data. Although, the amount of employees quitting their job remains steady and barely moves at all. Recessions come and go through layoffs, however quitting remains steady throughout whatever economic phase America goes through. 

This project utilizes 48 years of data recorded monthly to compare how employees end their job either through their choice or a layoff at the hands of the employer. 

## Where does the data come from?
The dataset is from QL Monthly (qlmonthly.com), a publicly published series built by Kathrin Ellieroth (Colby College) and Amanda Michaud (Federal Reserve Bank of Minneapolis) from their working paper "Quits, Layoffs, and Labor Supply" (2024). The series is created from the Current Population Survey (CPS), which is the monthly household survey created by the United States Census Bureau for the Bureau of Labor Statistics.The underlying data source (CPS) is a large, long-running government survey, and the authors are academic and Federal Reserve economists who update the series monthly and document their methodology in a public working paper. Since this is a government agency tasked with the creation of useful statistical data I do not believe that there is a political agenda with this source of data as they are simply trying to report on the rate of layoffs and employees quitting their jobs. However, they are trying to support their specific research argument which means that the choices of data used in this project might be biased to support their point.

## The Analysis
I imported the files into Google Sheets and cleaned up the data by ensuring that all decimal points were properly imported and then created three categorical columns to make the aggregation possible. Year, Decade, and Period (Before 2008 / 2008–2019 / 2020–Present).

[My analysis in Google Sheets](https://docs.google.com/spreadsheets/d/1mR3h4tt27y1sm2R02ipTvCi3AoI_BoSyiT2nIP-aA8w/edit?usp=sharing)

Then using the prime age dataset to focus on the workers from 25-55 as the primary series, I was able to build two pivot tables to figure out the quit rate and layoff rates based on the periods and decades. Something that stood out to me was that during the periods analysis the averages are nearly the same from each other which hints to a baseline rate of quitting and layoffs over a long period of time. Quit rates sit between 0.79 and 0.86 in every era; even the 2020-Present period, which contains both the COVID collapse and the "Great Resignation," averages out to normal. The charts are important because they are able to reveal the drama and point out specifically what the averages are.

## The Charts 

<img width="1240" height="1104" alt="JJ0PX-quitting-vs-layoffs-" src="https://github.com/user-attachments/assets/79764442-e809-4e2c-a48f-1a923a7f857e" />
Chart 1: This chart shows the monthly quit and layoff rates for US workers between 25-55. There is a sharp increase during April 2020 while in other periods there is a trendline that the rates fall in between. Source: Ellieroth & Michaud (2024), QL Monthly.

<img width="1240" height="1172" alt="JJ0PX-layoffs-peaked-in-the-1980s-" src="https://github.com/user-attachments/assets/1d806f87-655f-4976-89a5-227249a88677" />
Chart 2: Average monthly layoff and quitting rates by each decade. The layoffs peaked in the 1980's and are lowest during the 2020s. Quitting rates have gone downwards as the labor market has gotten calmer. Source: Ellieroth & Michaud (2024), QL Monthly.

Altogether the charts show a different point of view apart from the pivot tables because layoffs are volatile and easily affected by recessions. During each period there is a major recession that caused the layoffs to spike during that time. Meanwhile, quitting rates are stable and declinging across nearly half a century. Layoffs are what the economy does to workers; quits are what workers feel confident enough to do.

## Methods and limitations
There are a few limitations that stem from our data set. One of the most important limitations is that the Quits rate is not the JOLTS quit rate. The BLS JOLTS survey counts workers jumping directly to another job which the quits rate from the dataset used in this project does not. That's why the Great Resignation barely registers here, most 2021–22 quitters were job-hoppers, not labor-force leavers. Additionally, the CPS is a survey of roughly 60,000 households so monthly rates carry sampling noise.

## Summary
The data shows a labor market that records jobs ending in two different ways. Layoff separations are the volatile ones which are defined through bad business cycles while voluntary quits are decreasing as more and more Americans are tied down to their jobs. Both datapoints are at their lowest levels in 48 years which means a labor market with very little churning as companies do not fire employees and employees are not leaving on their own. There are some ethical concerns with this projects since the prime age average that was used in this project does not show differences by industry, race, gender, income, and location. Thus, this data can be interpreted out of context while in real life there are areas being more impacted than others. For example in April of 2020, the layoffs fell hardest on low wage service workers which was an outlier that was evened out by the rest of the workforce. Further reporting that would make this project complete include interviews with employees and a breakdown into filters like industry, gender, education and so on. 

**Data source:** Ellieroth, K. & Michaud, A. (2024). Quits, Layoffs, and Labor Supply. QL Monthly. https://sites.google.com/qlmonthly.com/home

Analysis: Google Sheets workbook — pivot tables on the Prime Age tab.

Charts: Created with Datawrapper.
