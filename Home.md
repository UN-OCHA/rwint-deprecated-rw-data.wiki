# Welcome to the rw-trends-v3 wiki!

ReliefWeb is happy to launch the alpha version of the new RW Data Snapshot. With this new tool, data analysts will be able to perform historically (since 1996) and monthly data analysis regarding the content that ReliefWeb has published and how many users (sessions) have visited that content.

ReliefWeb's editorial team collects and curates humanitarian news from reliable sources of information, categorize the news into different categories and publish it in ReliefWeb. Now, we are getting out this information and how our users visit ReliefWeb and bringing it to you.

If you are a partner of ReliefWeb and want to access ReliefWeb Google Analytics, please fill in this [form](https://docs.google.com/a/reliefweb.int/forms/d/e/1FAIpQLSe3CjTydCDUXah174ZRNsmenAIRlJn8TUbAFzTgzR6LpYpPSw/viewform) with an authorized ReliefWeb email (it should also be a Google account).

Let us check some of the cool stuff that you can do with this tool.

## Getting data about my frequent searches.

Do you use ReliefWeb filter system? If you do, then you will probably find this tool useful. With the filters in ReliefWeb you can get access to the content that matches your search criteria. With this tool you can get the number of content that exists with that criteria and even how many people is interested in the same searches!

## Analyzing reports historically

Do you want to know more about ReliefWeb reports talking about [Somalia](https://reliefweb.github.io/rw-trends-v3/?content_type=reports&dimension-country=Somalia&metric=content+published) since 1996? You can check what has been the the most popular topic for the country or what has been the most affected group. And what about knowing knowing the country, language, gender, age and technology ([[1|note-1]]) used by the people reading content related to Somalia?

As you just saw with countries, you can perform the same analysis with any of the dimensions that appear in the filters. You can check ReliefWeb’s news coverage relating a disaster (ie: [Haiti Earthquake in Jan 2010](https://reliefweb.github.io/rw-trends-v3/?content_type=reports&dimension-disaster=Haiti%3A+Earthquakes+-+Jan+2010&metric=content+published)), the geographical distribution of a certain disaster type (ie: [Epidemic](https://reliefweb.github.io/rw-trends-v3/?content_type=reports&dimension-disaster_type.name=Epidemic&metric=content+published)) or get data about what organizations are most active posting humanitarian news tagged with the topic [Gender](https://reliefweb.github.io/rw-trends-v3/?content_type=reports&dimension-theme=Gender&metric=content+published).

## Looking for my organization’s content readership

Is you content being re-published in ReliefWeb? Do you want to know how much of your content was published in ReliefWeb last month? What is the focus of that content (which countries, themes or disasters are the most published)? And what is the profile of your readers(1)? And next, you can analyze your readership in ReliefWeb: What was the impact of my content? What was the most read theme, country, disaster…? 

You can check the data relating number of content in this [dashboard](https://reliefweb.github.io/rw-trends-v3/?content_type=reports&dimension-source=UN+Office+for+the+Coordination+of+Humanitarian+Affairs+%28OCHA%29&metric=content+published), changing the Organization from OCHA to yours and the Created Date with the month you want to analyze. For data about readership just change the metric from Content Published to [Sessions](https://reliefweb.github.io/rw-trends-v3/?content_type=reports&dimension-source=UN+Office+for+the+Coordination+of+Humanitarian+Affairs+%28OCHA%29&metric=sessions) and change the Date visited with the month of analysis for the visits (for more information about this two dates, please read the “What is the difference between Created date and Visited date?”[insert link]). 
Tip: you can have the two dashboards (number of content and number of sessions) side to side to compare the data about content and sessions! (see section [“Comparing number of content and sessions”](https://github.com/reliefweb/rw-trends-v3/wiki/Home/_edit#tip-comparing-number-of-content-and-sessions))

## How is the content of my national office performing month by month?

Imagine that in your organization you have different offices distributed in different countries. ReliefWeb usually republish the content that they generate. How to know how many people read that content and what is their profile?

Select Reports, your organization (let’s set OCHA this time), the country of your national office (ie: Somalia) and the month we want to analyze. In that dashboard you will get the number and tags of the content produced by your office and posted into ReliefWeb. If you change the metric to Sessions, you can see the readership of that content. 
Tip: you can have the two dashboards side to side to compare the data about content and sessions! (see section “Comparing number of content and sessions”[insert link])

## Analyzing last month trends
Have you ever wondered about what ReliefWeb's editorial team is working on and the impact of this work? 

Just select a month in the Date Created filter and you will see what was the focus of ReliefWeb’s content for that month. Also, you can check the readership of that content by changing the metric to sessions.

## What jobs are humanitarian workers looking for last month? 
(Addressing my jobs to the right candidates)

Are you a job poster and using ReliefWeb’s platform? Maybe you want to know what were the tags of the most visited jobs as there would be more job seekers looking for those. 

Simply select the Sessions metric and set Content type to Jobs. You will get an overview of the most popular tags browsed by ReliefWeb users as well as their user profile (at the bottom, in the User Data section). If you want the data for a specific month (let’s say last month), just select that month in Date Visited and you will get that data. 

## Finding a job within a Humanitarian organization

Let’s imagine that I work in Information Management, I have 7 years of experience and I am looking for a Humanitarian job. What are the most looked themes so I could get some training and what are the most active organizations looking for my profile? 

Just select that information in the filters and the dashboard will show you historical data about the jobs that you are looking for. Also, if you change the date created filter month by month, you can check the detail for each month.

## Improving my knowledge through training

Imagine that as a result of my previous research, I realized that I have to improve my knowledge about Coordination and I am looking for an online course. 

With this data I can check what are the organizations that historically have provided this kind of specific training. To see the result please check this dashboard.

## More use cases
* As a ReliefWeb content partner, I want to see usage statistics on content contributed my organization so that I can compare our performance with rival organizations. I want to get the impact of my content, by comparing the number of posts and the number of visitors to my posts.

Two windows: Content vs. Sessions
Country South Sudan
Organization World Food Programme
Month: June 2016

* As a member of OCHA's management board I want to see usage statistics about the overall status of ReliefWeb, based on the [monthly analytics report](https://trello-attachments.s3.amazonaws.com/55797bbce020cc72d47646cd/55e5cc8274244238a6e32847/ffc2ef1891301deaea27cc5d4a7e9475/RW_Monthly_analytics_April_2016.pdf). Possibly, want to analyze the impact of our content (produced vs. viewed).

No filters

* As an editor of RW, I want to know the impact of our headlines over time and the different impact that one report has when it is tagged as headline vs. other "regular" reports. I want to see also the top N read headlines for a certain period/country/disaster.

Not available yet. Widget with most seen reports.

* As an editor of RW I want to have an easy way to identify the "balance" of information about different countries and disasters and see if the number of content posted is related to the defined priority of those countries/disasters/topics.

Two windows: Content vs. Sessions
Disaster Sahel Crisis
Organization UN Office for the Coordination... (OCHA)
Month: May 2016

* As an Information Management Officer based in Bangkok working with OCHA (as organization/source), I want to know how my reports are performing in Fiji.

Two windows: Content vs. Sessions
Country Fiji
Organization UN Office for the Coordination... (OCHA)
Month: May 2016

* As a job seeker with 10 years of experience working in ICT, I want to know which countries and organizations are more suitable to look for my profile based in the information of the last months

* Partners want to report how successful they are at ReliefWeb.
* A partner organization wants to see the evolution of the content related to people with disabilities.
* A lot of partners are concerned about their sessions or page views, but not so much about the content published. It can be scary for many partners. If they see so many "sessions" or so little in content produced, they can get confused.
* Interesting: Year by year comparison. We could see that in 2015 the most popular disaster was Nepal.

## Some common questions:

### When filtering by a country, in the widget showing the countries, there appear a lot of them, what does that mean?
In ReliefWeb, for some dimensions, such as country, the content is categorized with multiple labels. For example, when there are reports about a certain region, the report is tagged with all the countries of the region. So, when you filter with a country, that widget shows all the countries that are also tagged (and related somehow in consequence) with the one you have chosen in the filter.

### Are the widget showing the total number of reports/jobs/trainings?
The sum of the values of each widget is not the number of total content. Each value is the number of reports tagged with that label. As a content can have more than one label, that report will be counted multiple times. 
For example, this report, which is tagged with Turkey, Jordan, Lebanon and Syrian Arab Republic, will count +1 in each of those countries’ labels. 


## Google Analytics limitations
* Sampling data in Analytics
* The data from Google Analytics is aggregated. It only works with the first 1000 rows returned by the Google Analytics API and not with the whole data.
* Number of concurrent queries

## Tip: Comparing number of content and sessions

You can compare the number of sessions with the number of content published if you open two browser windows and moving each window side to side of the screen. Here are some instructions to do it easily on [Windows](http://lifehacker.com/5828453/move-windows-around-quickly-using-your-keyboard-in-windows-7) and [Mac](https://support.apple.com/en-us/HT204948(.


## What is the difference between Created date and Visited date?

There are two dimensions relating to dates. These are Created date and Visited date. 
Created date refers to content. It is the date when a content was first created in ReliefWeb.
Visited date refers to users and sessions. It is the date which we want to analyze the number of sessions. This metric will only appear if the selected metric is Sessions. 
Please, note that by default and when Content published metric is selected, the User Data refers always to the actual month. If we want other month, we should change the metric to Sessions and set the month we want to analyze in Date Visited.
In this way, we could want to analyze what was the readership of the content created in May during June. For this, just select May in Date Created and June in Date Visited.

## About the data sources

* Google Analytics API: Data for sessions disaggregated by dimension is available only since April 2016. That is why this is the April 1st, 2016 is the minimum date you can choose for date visited. The data displayed is based in the tagging of each content, to expose that into Google Analytics, we are using custom dimensions.

## Navigating through the dashboard
[EXPLAIN FILTERS, WIDGETS, DIMENSIONS, SESSIONS. HOVER/TAP OVER NAMES and BARS to see %]

* Metrics and dimensions. 

Basically a metric is any type of measure of a certain indicator. For this application, we are using two metrics: number of content published in ReliefWeb and number of Sessions visiting the content in ReliefWeb. In Wikipedia there is a more complete and accurate definition. This is the Google definition for session as used in this tool.
A dimension is each one of the parameters of characteristics from which we can analyze the metrics. In actual CMS, dimensions could be equivalent to the fields of each content. For more information, please, read this article in the Wikipedia.
If you want to know more about metrics, dimensions and data warehouse model, we would recommend to read “The Data Warehouse Toolkit” by Ralph Kimball and Margy Ross.


* Browsing with your smartphone or tablet? 

The application is ready for displaying in smartphones and tablets.
If you want to see the complete names of the values in the widgets, just tap on the name and it will display. Also, if you tap on the bars, you will see the percentage of content/sessions that match that value.



* Known issues

Extracting data from Google Analytics can be slow sometimes. So, please be patient while getting Sessions information. We are working on a cache system to improve the speed.


[note-1](1) When talking about users we are getting information about sessions. For more information please refer to Google’s definition of Session.

-----

- And what about knowing how was the news coverage of a certain disaster?


There are several tags (or dimensions from now on) for ReliefWeb's content


SHARE YOUR RESULTS
PROVIDE YOUR INPUTS
ARE THERE BUGS OR IMPROVEMENTS?
SOMETHING MISSING?