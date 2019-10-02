**Welcome to the Algerian-Weather-History-2009---2019- wiki!**

this dataSet is a part of our Project [Umbrella (weather prediction)](https://github.com/AbdouTlili/Umbrella-opensouece-weather-prediction-project-) 

the dataBase contains Algerian weather information for 10 years ( 2009 - 2019 )
it contains : 
 * 44 out of 48 Algerian divisions ( Wilayas ) .
 * up to 8 records per day in different hours .
 * 10 meteorological parameters :
     1. the exact date and hour of the record.
     2. the recorded temperature (Celsius degree).
     3. the min and max temperature of the day (Celsius degree).
     4. the recorded pressure (millibars).
     5. the wind direction.
     6. the wind force.
     7. the cloud density.
     8. the cloud height 
     9. the recorded precipitation (millimeter).
     10.the humidity (percentage)

## Meteorological parameters encode :

  * DT : date in the format  YYYY.MM.DD HH:MM <br>
  * T : temperature in Celsius.<br>
  * Po : the atmosphere pressure in Millibars.<br>
  * DD : wind direction encoded <br>

  | code  | Meaning |
  | --- | --- |
  |  clm-pas-vent | calm, no wind  |
  | est | east |
  | nord | nord |
  | ouest | west |
  | sud | south |

       P.S : you may find combined directions like : "ouest-nord-ouest" which means that the wind direction is "west to northwest" 
  * Ff : the wind force, integers starts from 0 ( no wind ) represents the wins speed ( km/h)
  * N : 

|initial percentage  | 	DB coding |
  | --- | --- |
|no clouds |	0.0|
|10% or less, but not 0% |	0.5|
|10% 	|1.0|
|10–20%	|1.5|
|20%	|2|
|.	|.|
|.	|.|
|70–80%	|7.5|
|80%	|8.0|
|80–90%|	8.5|
|90%	|9.0|
|90 or more, but not 100%|	9.5|
|100%	|10.0|

  
