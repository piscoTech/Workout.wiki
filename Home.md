Workout is able to export any workout saved in the Health app to a CSV file with date and time of the workout, heart rate, distance, speed and pace (if available) and a minute-by-minute break up of the data for supported workouts.

##Detailed workouts
_Refer to [[this guide|Add-detailed-workout]] to add other workout types_

The following workout types currently support minute-by-minute details with specified data:
- **Running:** pace, heart rate, step count
- **Swimming:** speed, heart rate, stroke count (only on iOS 10 and later)

Workout load data in SI units but support different prefixes for distances, if a workout type needs prefixes different from kilo- (the default) create a dedicated subclass as specified [[here|Add-detailed-workout]] following only point 4.i., 5. and 6. 

##Settings & Troubleshooting 
_For compile time setup please refer to [README.md](https://github.com/piscoTech/Workout/blob/master/README.md)_

Health data is loaded from all sources but since both Apple Watch and iPhone record steps simultaneously you have to specify one of these, or a custom source, as the single source for step data, if steps are not available make sure you selected the correct source.

In case some data is not loaded you can manually authorize access by tapping _Authorize Health data access_, if no prompt is displayed open Health app > Sources > Workout and enable access to data.