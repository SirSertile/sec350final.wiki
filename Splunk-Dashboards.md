# Failed/Successful Logins
* Use this search
  - ```source="wineventlog:security" EventCode=4625 OR EventCode=4624```
  - 4624s are successful logins, and 4625s are unsuccessful logins.
* Create a pivot table 
* Select the Pie chart
  - Set the Color field to be dependent upon the EventCode
* Add this to the Overview dashboards created in previous tutorials