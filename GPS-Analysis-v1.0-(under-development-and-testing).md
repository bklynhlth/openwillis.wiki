<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 1.107 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Tue Nov 14 2023 09:34:26 GMT-0800 (PST)
* Source doc: GPS Analysis v1.0 methods
* Tables are currently converted to HTML tables.
----->



<table>
  <tr>
   <td>Date completed
   </td>
   <td>Oct 24, 2023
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

This function is used for summarizing geolocation information. Input is a CSV file containing timestamps, location information (latitude, longitude) and accuracy of GPS measurement from the source device.

The GPS data is first processed using the [forest](https://github.com/onnela-lab/forest) library, which includes modules for GPS processing and imputation. The missing data are imputed using a bidirectional imputation algorithm described in _“[Bidirectional imputation of spatial GPS trajectories with missingness using sparse online Gaussian Process](https://pubmed.ncbi.nlm.nih.gov/34100950/)” _by G. Liu and J.P. Onnela. Then, the data are separated into flights and pauses, where a flight “is defined to be a longest straight-line trip of a particle from one location to another without a directional change or pause” (taken from [forest documentation](https://forest.beiwe.org/en/latest/jasmine.html)).

This matrix of flights and pauses is then used to calculate summary statistics of interest, at an hourly or daily level. The timestamps are converted to date and time using the timezone string that corresponds to the location of the device. The possible values for timezone come from the [pytz](https://github.com/stub42/pytz) library and users can find a list of all possible values [here](https://gist.github.com/heyalexej/8bf688fd67d7199be4a1682b3eec7568). Home location is considered the place the source device spends the most amount of time at night between 7pm to 9am across the dataset.

The final output will include summary statistics for each hour or day respectively, that include the following:



* `datetime `of the summaries
    * YYYY-MM-DD for `daily`
    * YYYY-MM-DD HH_00_00 for `hourly`
* `observed_time`, which indicates how much of the GPS data were not imputed. At `'daily'` level, `observed_time_day` and `observed_time_night` are also included, which separate the observed_time into the one that is in the day (8am to 8pm) and the one that is at night (8pm to 8am).
* `dist_travelled`, which specifies the number of kms moved
* `home_time`, which are the number of hours spent at home
* `home_max_dist`, which indicates the maximum distance the person was from home
* `home_mean_dist`, which indicates the average distance the person was from home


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

