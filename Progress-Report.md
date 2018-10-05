#### Week 1:
* Read some budget basics from http://www.cbgaindia.org/primers-manual/lets-talk-about-budget/ and https://openbudgetsindia.org/budget-basics/.
* Set up scraping for expenditure and receipts based on yearly intervals for past 10 years i.e. till 2008.
* Set up wrangling script for wrangling the data, i.e. add required missing columns and concatenate similar reports year and DDO wise.
* plot the first bar chart to compare the distribution of GROSS amount ddo wise.

#### Week 2:
* Discussed with Akshay regarding how and what to analysis.
* update scraper to collect monthly data between custom dates.
* wrote functions for plotting soe and ddo wise expenditure data for simple comparisons over SOEs, districts and timeseries distribution.

#### Week 3:
* Updated scraper to scrape only from the 10th query i.e. which gives the consolidated data from all the parameters.
* Also, now only scraping using one big interval instead of yearly or monthly scraping as the consolidated datasets have the date of expenditure reported in them.
* Scraped new datasets, munged old ones and merged them into one.
* Created analysis reports and updated docs.

#### Week 4:
* Updated existing expenditure plots to use altair.
* Scraped and munged Receipt data.
* Done Receipt Analysis similar to Expenditure.

#### Week 5:
* Add more different analysis plots for Receipts.
* Comparative analysis for Receipts and Expenditure.