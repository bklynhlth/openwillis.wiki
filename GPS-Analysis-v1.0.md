<!-----



Conversion time: 1.57 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β35
* Mon Feb 05 2024 13:59:09 GMT-0800 (PST)
* Source doc: GPS Analysis v1.0 methods
* Tables are currently converted to HTML tables.
----->



<table>
  <tr>
   <td>Date completed
   </td>
   <td>Feb 5, 2024
   </td>
  </tr>
  <tr>
   <td>Release where first appeared
   </td>
   <td>v2.0
   </td>
  </tr>
  <tr>
   <td>Researcher / Developer
   </td>
   <td>Georgios Efstathiadis
   </td>
  </tr>
</table>



---


### 1 – Syntax


```
hourly, daily, summary = ow.gps_analysis(data_path = '', timezone = 'US/Eastern')
```



---


### 2 – Methods

This function is used for summarizing geolocation information. It requires two inputs. The first is a CSV file containing four columns: timestamps, latitude, longitude, and the accuracy of GPS measurement from the source device. The second is the timezone the data was collected in.

The GPS data is first processed using the [Forest](https://github.com/onnela-lab/forest) library, which includes modules for GPS processing and imputation. The missing data are imputed using a bidirectional imputation algorithm described in _“[Bidirectional imputation of spatial GPS trajectories with missingness using sparse online Gaussian Process](https://pubmed.ncbi.nlm.nih.gov/34100950/)”_ by G. Liu and J.P. Onnela. Then, the data are separated into flights and pauses, where a flight “is defined to be a longest straight-line trip of a particle from one location to another without a directional change or pause” (taken from [forest documentation](https://forest.beiwe.org/en/latest/jasmine.html)).

This matrix of flights and pauses is then used to calculate summary statistics of interest, at an hourly and daily level. The timestamps are converted to date and time using the timezone string that corresponds to the location of the device. The possible values for timezone come from the [pytz](https://github.com/stub42/pytz) library and users can find a list of all possible values [here](https://gist.github.com/heyalexej/8bf688fd67d7199be4a1682b3eec7568). Home location is considered the place the source device spends the most amount of time at night between 7pm to 9am across the dataset.

The csv file needs to contain at least 60 observations per hour for at least 5% of the hours of analysis in order to contain enough information to process and impute any missing data. Additionally the dataset needs to contain data in the 7pm to 9am interval otherwise the home location cannot be inferred and the analysis will fail.

The final output will include summary statistics for each hour or day respectively:



* `datetime `of the summaries
    * YYYY-MM-DD for `daily`
    * YYYY-MM-DD HH_00_00 for `hourly`
* `observed_time`, which indicates how much of the GPS data were not imputed. At `'daily'` level, `observed_time_day` and `observed_time_night` are also included, which separate the observed_time into the one that is in the day (8am to 8pm) and the one that is at night (8pm to 8am).
* `dist_travelled`, which specifies the number of kms moved
* `home_time`, which are the number of hours spent at home
* `home_max_dist`, which indicates the maximum distance the person was from home
* `home_mean_dist`, which indicates the average distance the person was from home


#### 2.1 – Hourly measures

The function’s first output is an hourly level summary. This includes:



* `datetime` of the measure - “YYYY-MM-DD HH_00_00” for format.
* `observed_time`, which indicates how much of the GPS data was not imputed, but observed in the input file.
* `dist_travelled`, which specifies the number of kms moved.
* `home_time`, which is the number of hours spent at home.
* `home_max_dist`, which indicates the maximum distance the person was from home.
* `home_mean_dist`, which indicates the average distance the person was from home.


#### 2.2 – Daily measures

The function’s second output is a daily level summary. This includes:



* `datetime` of the measure - “YYYY-MM-DD” for format.
* `observed_time`, which indicates how much of the GPS data were not imputed, but observed in the input file.
* `observed_time_day`, which indicates how much of the GPS data was not imputed, but observed in the input file in the day (8am to 8pm).
* `observed_time_night`, which indicates how much of the GPS data was not imputed, but observed in the input file in the night (8pm to 8am).
* `dist_travelled`, which specifies the number of kms moved.
* `home_time`, which is the number of hours spent at home.
* `home_max_dist`, which indicates the maximum distance the person was from home.
* `home_mean_dist`, which indicates the average distance the person was from home.


#### 2.3 – Summary

The `summary` dataframe compiles file-level information. It mostly includes the mean and standard deviation of the daily measures.



* `no_days`, the number of days analyzed \
length of daily dataframe
* `total_observed_time`, the total time of observation \
sum of `observed_time` from the daily summary statistics
* `mean_move_time`, the average time spent moving per day \
mean of `move_time` from the daily summary statistics
* `sd_move_time`, the standard deviation of time spent moving per day \
std of `move_time` from the daily summary statistics
* `mean_pause_time`, the average time spent idle per day \
mean of `pause_time` from the daily summary statistics
* `sd_pause_time`, the standard deviation of time spent idle per day \
std of `pause_time` from the daily summary statistics
* `mean_dist_travelled`, the average distance traveled per day \
mean of `dist_travelled` from the daily summary statistics
* `sd_dist_travelled`, the standard deviation of distance traveled per day \
std of `dist_travelled` from the daily summary statistics
* `mean_home_time`, the average time spent at home per day \
mean of `home_time` from the daily summary statistics
* `sd_home_time`, the standard deviation of time spent at home per day \
std of `home_time` from the daily summary statistics
* `mean_home_max_dist`, the average max distance from home per day \
mean of `home_max_dist` from the daily summary statistics
* `sd_home_max_dist`, the standard deviation of max distance from home per day \
std of `home_max_dist` from the daily summary statistics
* `mean_home_mean_dist`, the average mean distance from home per day \
mean of `home_mean_dist` from the daily summary statistics
* `sd_home_mean_dist`, the standard deviation of mean distance from home per day \
std of `home_mean_dist` from the daily summary statistics


---


### 3 – Inputs


#### 3.1 – `data_path`


<table>
  <tr>
   <td>Type
   </td>
   <td>String
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Path to CSV that contains GPS data.
   </td>
  </tr>
</table>



#### 3.2 – `timezone`


<table>
  <tr>
   <td>Type
   </td>
   <td>String
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The time zone at which the GPS data are collected. Time zone codes are the same as used in pytz, a list can be found <a href="https://gist.github.com/heyalexej/8bf688fd67d7199be4a1682b3eec7568">here</a>.
   </td>
  </tr>
</table>



---


### 4 – Outputs


#### 4.1 – `hourly`


<table>
  <tr>
   <td>Type
   </td>
   <td>pd.DataFrame
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Hour-level summary statistics for GPS data.
   </td>
  </tr>
</table>


The data frame is the transpose of the table below: 


<table>
  <tr>
   <td>datetime
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>observed_time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>move_time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>pause_time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>dist_travelled
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>home_time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>home_max_dist
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>home_mean_dist
   </td>
   <td>
   </td>
  </tr>
</table>


 


#### 4.1 – `daily`


<table>
  <tr>
   <td>Type
   </td>
   <td>pd.DataFrame
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Day-level summary statistics for GPS data.
   </td>
  </tr>
</table>


The data frame is the transpose of the table below: 


<table>
  <tr>
   <td>datetime
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>observed_time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>observed_time_day
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>observed_time_night
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>move_time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>pause_time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>dist_travelled
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>home_time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>home_max_dist
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>home_mean_dist
   </td>
   <td>
   </td>
  </tr>
</table>



#### 4.1 – `summary`


<table>
  <tr>
   <td>Type
   </td>
   <td>pd.DataFrame
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>File-level summary statistics for GPS data.
   </td>
  </tr>
</table>


The data frame is the transpose of the table below: 


<table>
  <tr>
   <td>no_days
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>total_observed_time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>mean_move_time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>sd_move_time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>mean_pause_time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>sd_pause_time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>mean_dist_travelled
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>sd_dist_travelled
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>mean_home_time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>sd_home_time
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>mean_home_max_dist
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>sd_home_max_dist
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>mean_home_mean_dist
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>sd_home_mean_dist
   </td>
   <td>
   </td>
  </tr>
</table>



---


### 5 – Example use


```
hourly, daily, summary = ow.gps_analysis(data_path = 'data.csv', timezone = 'US/Eastern')
```



```
daily.head(x)
```



<table>
  <tr>
   <td>datetime
   </td>
   <td>observed_time
   </td>
   <td>observed_time_day
   </td>
   <td>observed_time_night
   </td>
   <td>move_time
   </td>
   <td>pause_time
   </td>
   <td>dist_travelled
   </td>
   <td>home_time
   </td>
   <td>home_max_dist
   </td>
  </tr>
  <tr>
   <td>2023-09-20
   </td>
   <td>6.24
   </td>
   <td>3.12
   </td>
   <td>3.12
   </td>
   <td>2.4
   </td>
   <td>21.6
   </td>
   <td>2.12
   </td>
   <td>18.2
   </td>
   <td>1.02
   </td>
  </tr>
  <tr>
   <td>2023-09-21
   </td>
   <td>5.65
   </td>
   <td>2.65
   </td>
   <td>3
   </td>
   <td>8.6
   </td>
   <td>15.4
   </td>
   <td>4.15
   </td>
   <td>17
   </td>
   <td>0.25
   </td>
  </tr>
</table>



---


### 6 – Dependencies

Below are dependencies specific to calculation of this measure.


<table>
  <tr>
   <td>Dependency
   </td>
   <td>License
   </td>
   <td>Justification
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/onnela-lab/forest">Forest</a>
   </td>
   <td>BSD 3-Clause
   </td>
   <td>Used for GPS imputation algorithm and basic GPS trajectory processing
   </td>
  </tr>
</table>

