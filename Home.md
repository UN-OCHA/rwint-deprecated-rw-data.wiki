# Welcome to the rw trends v3 wiki!

ReliefWeb is happy to launch the alpha version of the new RW Data Snapshot. With this new tool, data analysts will be able to perform historically (since 1996) and monthly data analysis regarding the content that ReliefWeb has published and how many users (sessions) have visited that content.

ReliefWeb editorial team collects and curates humanitarian information from more than 4,000 verified sources, including reports, job announcements, and training opportunities. With ReliefWeb Data Snapshots, we are now making public the data that we have gathered about the content published and the users accessing ReliefWeb. RW Data Snapshots also provides historical data about published Jobs and Training.

If you are a partner of ReliefWeb and want to access ReliefWeb Google Analytics, please fill in this [form](https://docs.google.com/a/reliefweb.int/forms/d/e/1FAIpQLSe3CjTydCDUXah174ZRNsmenAIRlJn8TUbAFzTgzR6LpYpPSw/viewform) with an authorized ReliefWeb email (it should also be a Google account).

Visit the [[Use cases page|some-use-cases]] to see some of the cool stuff that you can do with this tool.

Important note: The product is yet an Alpha version. There is a limitation in the number of requests that can be done to Google Analytics API and it is possible that at some time of the day, that quota runs out. We are looking to develop a cache system to mitigate this issue. If you want to see the number of sessions and find this issue, please, save the URL and check it again the next day. Sorry for any inconvenience.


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