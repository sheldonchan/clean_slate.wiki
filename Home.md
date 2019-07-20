## Introduction

Our current data efforts for the MA clean slate project are towards answering the following questions for our partners:

* How many people (under age 21) eligible for expungement today?
* How many people (under age 21) who are ineligible because they have a charge that is on the list of ineligible offenses (per section 100J)?
* How many people (under age 21) who have only one offense on their record?
* How many people (of any age) with marijuana possession charges?

## Primary Data sets

### [MA State Police CrimeSolv](https://masscrime.chs.state.ma.us/)

CrimeSOLV is crime data from police agencies in Massachusetts which report data to the Crime Reporting Unit in the format of the "National Incident Based Reporting System." The majority of police agencies now use this way of reporting their crime data. However, this is an incomplete data source (does not include all cities and towns, e.g. Boston) and cannot be considered state official statistics.

We can still run a preliminary [analysis](https://github.com/sheldonchan/clean_slate/blob/master/notebooks/Arrest%20crime%20statistics.ipynb) of this data.

### [FBI NIBRS Data](https://crime-data-explorer.fr.cloud.gov/downloads-and-docs)

Incident-based data by state, summary data with estimates, and data on specific topics like assaults on law enforcement officers, hate crime, or human trafficking are available for download in CSV files. Data is also available via the Crime Data API access to UCR data. The Uniform Crime Reporting (UCR) Program provided updated data for 2017 on September 24, 2018.

### SRS

### State proxy

Can we use another state as a proxy for estimating the answers to the questions we are interested? If so, which state can we use? 

In order to answer this question, we look at FBI crime statistics to compare the crime rates for relevant categories and create a distance metric between each state and Massachusetts. Based on this [analysis](https://github.com/sheldonchan/clean_slate/blob/master/notebooks/State%20proxy%20comparison.ipynb), Pennsylvania offers the closest match in terms of similarities in crime rates. 

## Other analyses / data work

### Mapping of the master crime list to NIBRS incident categories

### Analysis of the homogeneity of the FBI categories in the master crime list
Initial [analysis](https://github.com/bffcorianne/cfb_cleanslate_macrime/blob/master/master_crimes_list_analysis.md) of the master crime list by FBI category. 

## Other research topics

The following are additional questions that we may not have explicit data to come up with a concrete number; however, we can layer on some simple heuristics e.g. 

* Detailed crime info – E.G.: pot possession over 2 oz. vs. under; motor vehicle offenses
* Percentage of crimes within categories where some crimes are expungable and some are not
* Number of crimes per person or the number of people with one crime
* Number of crimes committed concurrently
* Number of people who have uniquely committed a crime
* Recidivism rate
* Dataset with trial outcome - mistrial, charges dropped, etc.
* What % of people are actually convicted for different types of crimes
* How long does it take from arrest to conviction (edited) 
* Time to conviction 
* Crimes now legal
* % mistrial / dropped charges / plea deal

## Current questions
* Are the CrimeSolv and FBI NIBRS data identical? [Sheldon]
* How do we find data for jurisdictions like Boston/Lawrence that are excluded from the CrimeSolv and FBI NIBRS data? For Boston (and BPS, state and MBTA police) we can get incident level data direct from the agency.
* What is the homogeneity of FBI categories in the master crime list? [Corianne]
* Collection and analysis of Pennsylvania data [Michelle, Edwin and team]