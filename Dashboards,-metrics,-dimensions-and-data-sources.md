### What is a dashboard?
In Reliefweb Data Snapshot we call dashboard to a pre-defined combination of filters showing data in the widgets. For example, if I have filtered the app with my Organization and one of the most popular countries that we work at, all the page with the filters applied and the data shown is a dashboard. 
Each dashboard has an unique URL, this way you can save it and share it with other people.

### Metrics and dimensions
Basically a metric is any type of measure of a certain indicator. It is equivalent to a [fact in Data Warehouse](https://en.wikipedia.org/wiki/Data_warehouse#Facts) or a [measure](https://en.wikipedia.org/wiki/Measure_(data_warehouse))

For this application, we are using two metrics: number of content published in Reliefweb and number of Sessions visiting the content in Reliefweb. 
This is the Google definition for [session](https://support.google.com/analytics/answer/2731565?hl=en) as used in this tool. In this documentation, sometimes you will see that we talk about the number of users. This is not strictly right as we are really measuring sessions and not users. Anyway, talking about users is more intuitive than sessions. 

A [dimension](https://en.wikipedia.org/wiki/Dimension_(data_warehouse)) is each one of the parameters of characteristics from which we can analyze the metrics. For this application, a dimension can be seen as the fields of each content type. 

If you want to know more about the foundations of metrics, dimensions and data warehouse models, we would recommend to read these two classic books: “The Data Warehouse Toolkit” by Ralph Kimball and Margy Ross and "Building the Data Warehouse" by Bill Inmon.

### Data sources
Reliefweb Data Snapshots gets the data from two data sources: 
- From Google Analytics through its API, we get the number of Sessions. We get the information aggregated by the dimensions shown in each widget and filtered with the selected values.
- From Reliefweb through its API, we get the number of contents published. We aggregate the number of contents by facets (dimensions for our application). For more information about Reliefweb API, please check [this documentation](http://apidoc.rwlabs.org/).

If you use Tableau and want to do your own analysis from Reliefweb API, you can use the [ReliefWeb API Web Data Connector for Tableau](https://github.com/reliefweb/acaps-rw-tableau) by ACAPS.

#### Some notes about the displayed Sessions (and Google Analytics API)
Google Analytics API have some limitations:
- The data shown about sessions, usually is not for all the visitors of Reliefweb. Google Analytics usually samples the data so the processing time and storage is lower. For each widget, you can see the size of the sample that Google Analytics is using.
- The responses of Google Analytics API have a limitation of 1,000 rows. Some of the widgets won't show accurate numbers as the data is gathered from those 1,000 rows. Anyway, it provides a good estimation for trends and analysis.
- There is a limitation in the number of concurrent queries per user (10 exactly). This means that sometimes, if you are looking for sessions, some widgets can show an error messages about concurrent requests. If this is the case, please, refresh the browser.
- There is a limitation in the number of requests that can be done to Google Analytics API and it is possible that at some time of the day, that quota runs out. We are looking to develop a cache system to mitigate this issue. If you want to see the number of sessions and find this issue, please, save the URL and check it again the next day.
- Data for sessions dis-aggregated by dimension is available only since April 2016. That is why this is the April 1st, 2016 is the minimum date you can choose for date visited. The data displayed is based on the tagging of each content, to expose that into Google Analytics, we are using custom dimensions.