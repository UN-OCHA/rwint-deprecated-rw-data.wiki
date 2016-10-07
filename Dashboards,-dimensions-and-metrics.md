### What is a dashboard?
In ReliefWeb Data Snapshot we call dashboard to a pre-defined combination of filters showing data in the widgets. For example, if I have filtered the app with my Organization and one of the most popular countries that we work at, all the page with the filters applied and the data shown is a dashboard. 
Each dashboard has an unique URL, this way you can save it and share it with other people.

### Metrics and dimensions
Basically a metric is any type of measure of a certain indicator. It is equivalen to a [fact in Data Warehouse](https://en.wikipedia.org/wiki/Data_warehouse#Facts) or a [measure](https://en.wikipedia.org/wiki/Measure_(data_warehouse))

For this application, we are using two metrics: number of content published in ReliefWeb and number of Sessions visiting the content in ReliefWeb. 
This is the Google definition for [session](https://support.google.com/analytics/answer/2731565?hl=en) as used in this tool. In this documentation, sometimes you will see that we talk about the number of users. This is not strictly right as we are really measuring sessions and not users. Anyway, talking about users is more intuitive than sessions. 

A [dimension](https://en.wikipedia.org/wiki/Dimension_(data_warehouse)) is each one of the parameters of characteristics from which we can analyze the metrics. In an actual CMS, a dimension could be equivalent to a field of each content. For more information, please, read this article in the Wikipedia.

If you want to know more about the foundations of metrics, dimensions and data warehouse models, we would recommend to read these two classic books: “The Data Warehouse Toolkit” by Ralph Kimball and Margy Ross and "Building the Data Warehouse" by Bill Inmon.