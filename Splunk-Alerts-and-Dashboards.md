# Failed/Successful Logins
* Use this search
  - ```source="wineventlog:security" EventCode=4625 OR EventCode=4624```
  - 4624s are successful logins, and 4625s are unsuccessful logins.
* Create a pivot table 
  - Add the Host field. This is important to distinguish between the hosts/
* Select the Bar chart
  - Set the Color field to be dependent upon the EventCode
  - Set the Y axis to be dependent upon the count of events
* Add this to the Overview dashboards created in previous tutorials