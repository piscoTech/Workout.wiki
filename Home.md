Workout is able to export any workout saved in the Health app to a CSV file with date and time of the workout, heart rate, distance, speed and pace (if available) and a minute-by-minute break up of the data for supported workouts.

# Detailed workouts
_Refer to [[this guide|Add-detailed-workout]] to add other workout types_

The following workout types currently support minute-by-minute details with specified data:
- **Running & Walking:** pace, heart rate, step count
- **Swimming:** speed, heart rate, stroke count (only on iOS 10 and later)

Workout load data in SI units but support different prefixes for distances, if a workout type needs prefixes different from kilo- (the default) create a dedicated subclass as specified [[here|Add-detailed-workout]] following only point 4.i., 5. and 6. 

# Settings & Troubleshooting 

Health data is loaded from all sources but since both Apple Watch and iPhone record steps simultaneously you have to specify one of these, or a custom source, as the single source for step data, if steps are not available make sure you selected the correct source.

In case some data is not loaded you can manually authorize access by tapping _Authorize Health data access_, if no prompt is displayed open Health app > Sources > Workout and enable access to data.

## Compile time setup
To change the app behaviour edit the following parameters in `Main.swift`:
- `authRequired`: Used to save the latest authorization requested in `UserDefaults`, when the former is greater than the saved value the user will be promped for authorization upon next launch, increment the former when adding new data to be read to support new workout as specified [[here|Add-detailed-workout]].
- `healthReadData`: List of type to be read in order to display data correctly for workouts, when new ones are added `authRequired` needs to be incremented.
- `adsEnable`: Display ads override, set this variable to `false` to always hide ads. If this is set to `true` ads will be displayed and hidden accordingly to In-App purchase.
- `adsID`: AdMob ads key.
- `maxPace`: Max allowed pace in seconds per kilometer, greater values will be considered `nil` as non relevant because they are too big.