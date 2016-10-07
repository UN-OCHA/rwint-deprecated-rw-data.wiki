# Welcome to the rw-trends-v3 wiki!

ReliefWeb is happy to launch the alpha version of the new RW Data Snapshot. With this new tool, data analysts will be able to perform historically (since 1996) and monthly data analysis regarding the content that ReliefWeb has published and how many users (sessions) have visited that content.

ReliefWeb editorial team collects and curates humanitarian information from more than 4,000 verified sources, including reports, job announcements, and training opportunities. With ReliefWeb Data Snapshots, we are now making public the data that we have gathered about the content published and the users accessing ReliefWeb. RW Data Snapshots also provides historical data about published Jobs and Training.

If you are a partner of ReliefWeb and want to access ReliefWeb Google Analytics, please fill in this [form](https://docs.google.com/a/reliefweb.int/forms/d/e/1FAIpQLSe3CjTydCDUXah174ZRNsmenAIRlJn8TUbAFzTgzR6LpYpPSw/viewform) with an authorized ReliefWeb email (it should also be a Google account).

Visit the [[Use cases page|some-use-cases]] to see some of the cool stuff that you can do with this tool.

Important note: The product is yet an Alpha version. There is a limitation in the number of requests that can be done to Google Analytics API and it is possible that at some time of the day, that quota runs out. We are looking to develop a cache system to mitigate this issue. If you want to see the number of sessions and find this issue, please, save the URL and check it again the next day. Sorry for any inconvenience.




## Some common questions:

### When filtering by a country, in the widget showing the countries, there appear a lot of them, what does that mean?
In ReliefWeb, for some dimensions, such as country, the content is categorized with multiple labels. For example, when there are reports about a certain region, the report is tagged with all the countries of the region. So, when you filter with a country, that widget shows all the countries that are also tagged (and related somehow in consequence) with the one you have chosen in the filter.

### Are the widgets showing the total number of reports/jobs/trainings?
The sum of the values of each widget is not the number of total content. Each value is the number of reports tagged with that label. As a content can have more than one label, that report will be counted multiple times. 
For example, this report, which is tagged with Turkey, Jordan, Lebanon and Syrian Arab Republic, will count +1 in each of those countries’ labels. 

### Some notes about the displayed Sessions (and Google Analytics API)
Google Analytics API have some limitations:
- The data shown about sessions, usually is not for all the visitors of ReliefWeb. Google Analytics usually samples the data so the processing time and storage is lower. For each widget, you can see the size of the sample that Google Analytics is using.
- The responses of Google Analytics API have a limitation of 1,000 rows. Some of the widgets won't show accurate numbers as the data is gathered from those 1,000 rows. Anyway, it provides a good estimation for trends and analysis.
- There is a limitation in the number of concurrent queries per user (10 exactly). This means that sometimes, if you are looking for sessions, some widgets can show an error messages about concurrent requests. If this is the case, please, refresh the browser.
- There is a limitation in the number of requests that can be done to Google Analytics API and it is possible that at some time of the day, that quota runs out. We are looking to develop a cache system to mitigate this issue. If you want to see the number of sessions and find this issue, please, save the URL and check it again the next day.
- Data for sessions dis-aggregated by dimension is available only since April 2016. That is why this is the April 1st, 2016 is the minimum date you can choose for date visited. The data displayed is based in the tagging of each content, to expose that into Google Analytics, we are using custom dimensions.

## What is the difference between Created date and Visited date?

There are two dimensions relating to dates. These are Created date and Visited date. 
Created date refers to content. It is the date when a content was first created in ReliefWeb.
Visited date refers to users and sessions. It is the date which we want to analyze the number of sessions. This metric will only appear if the selected metric is Sessions. 
Please, note that by default and when Content published metric is selected, the User Data refers always to the actual month. If we want other month, we should change the metric to Sessions and set the month we want to analyze in Date Visited.
In this way, we could want to analyze what was the readership of the content created in May during June. For this, just select May in Date Created and June in Date Visited.

## Tip: Comparing number of content and sessions

You can compare the number of sessions with the number of content published if you open two browser windows and moving each window side to side of the screen. Here are some instructions to do it easily on [Windows](http://lifehacker.com/5828453/move-windows-around-quickly-using-your-keyboard-in-windows-7) and [Mac](https://support.apple.com/en-us/HT204948).  

## About the data sources

## Navigating through the dashboard
[EXPLAIN FILTERS, WIDGETS, DIMENSIONS, SESSIONS. HOVER/TAP OVER NAMES and BARS to see %]

### Metrics and dimensions. 

Basically a metric is any type of measure of a certain indicator. For this application, we are using two metrics: number of content published in ReliefWeb and number of Sessions visiting the content in ReliefWeb. In Wikipedia there is a more complete and accurate definition. This is the Google definition for session as used in this tool.
A dimension is each one of the parameters of characteristics from which we can analyze the metrics. In actual CMS, dimensions could be equivalent to the fields of each content. For more information, please, read this article in the Wikipedia.
If you want to know more about metrics, dimensions and data warehouse models, we would recommend to read “The Data Warehouse Toolkit” by Ralph Kimball and Margy Ross.


### Browsing with your smartphone or tablet? 

The application is ready for displaying in smartphones and tablets.
If you want to see the complete names of the values in the widgets, just tap on the name and it will display. Also, if you tap on the bars, you will see the percentage of content/sessions that match that value.

## Known issues

Extracting data from Google Analytics can be slow sometimes. So, please be patient while getting Sessions information. We are working on a cache system to improve the speed.

-----

(1) When talking about users we are getting information about sessions. For more information please refer to Google’s definition of Session.