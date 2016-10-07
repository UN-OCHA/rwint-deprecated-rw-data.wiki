### Can I use the app with my smartphone or tablet?
Yes, you can! The application is ready for displaying in smartphones and tablets.

If you want to see the complete names of the values in the widgets, just tap on the name and it will display. Also, if you tap on the bars, you will see the percentage of content/sessions that match that value.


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

### What is the difference between Created date and Visited date?
There are two dimensions relating to dates. These are Created date and Visited date. 

Created date refers to content. It is the date when a content was first created in ReliefWeb.

Visited date refers to users and sessions. It is the date which we want to analyze the number of sessions. This metric will only appear if the selected metric is Sessions. 

Please, note that by default and when Content published metric is selected, the User Data refers always to the actual month. If we want other month, we should change the metric to Sessions and set the month we want to analyze in Date Visited.

In this way, we could want to analyze what was the readership of the content created in May during June. For this, just select May in Date Created and June in Date Visited.

### Tip: Comparing number of content and sessions
You can compare the number of sessions with the number of content published if you open two browser windows and moving each window side to side of the screen. Here are some instructions to do it easily on [Windows](http://lifehacker.com/5828453/move-windows-around-quickly-using-your-keyboard-in-windows-7) and [Mac](https://support.apple.com/en-us/HT204948).  
