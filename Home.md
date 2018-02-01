Welcome to the xDrip-Documentation wiki!
This is an unofficial documentation repository for xDrip+. 
Feel free to contribute 


# Main Page

### Header
In the header there is the following information:

Left:
* loB: [UNKNOWN]
* Last time the sensor sent data
* The calculated speed that available glucose  [TBC]

Right:
* The current glucose value. If the number is stricked it means the value is old because the device has not received any value from the sensor recently. If there is a warning sign it means [UNKNOWN]

### Glucose information:
* Orange bold dots: Glucose measurements higher than the "High Value" set in  Settings => Glucose Units
* Blue bold dots: Glucose measurements  in the target threshold
* Red bold dots: Glucose measurements lower than the "Low Value" set in  Settings => Glucose Units
* Purple bold dots: Glucose estimation

* Continuous straight orange line: "High Value" set in  Settings => Glucose Units
* Continuous straight red line: "Low Value" set in  Settings => Glucose Units
* Doted straight green line: 8h average
* Doted straight purple line: 24h average

### Insulin information:
* Continuous bold green: Projection of the available fast insulin in the body. This always ends at the bottom of the graph 
* Dotted thin green: UNKNOWN
* Purple thin green: UNKNOWN

### Events information
* Green diamond: Information of the insulin units[u] and/or carbs[g] (added manually). 
* Red dot: Calibration glucose value (added manually)


### [Left Menu (top left three lines button)](left-menu)
### [Right Menu(top right three dots button)](right-menu)