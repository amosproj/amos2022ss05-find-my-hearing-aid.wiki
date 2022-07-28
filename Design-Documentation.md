🏁 Final Status 🏁: July 27, 2022 | Version: 4

# Introduction
In this section, we will explain the underlying architecture of our app **Find my BLE-Device**. 

## Runtime Components

<img src="https://user-images.githubusercontent.com/74047429/172584484-82d6183b-c13e-4b15-9bb5-662afb4c08ba.jpg" alt="drawing" width="600"/>

To obtain the functionalities described in the [user documentation](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/wiki/User-Documentation), the project is divided into the following runtime components. The core part is the “Find my BLE device” application. The supportive platforms are Android and iOS. The smartphone communicates with BLE devices via [Bluetooh Low Energy](https://www.bluetooth.com/de/bluetooth-resources/intro-to-bluetooth-low-energy/). The application can save multiple BLE devices. In order to show your current location and save the latest position of your BLE device(s), the app uses the smartphones internal GPS antenna to receive the current location.

## Code Components

Our App is based on the Xamarin Framework, which allows us to build for both, Android and iOS devices. It uses the respective software-interfaces of the OS to communicate to a BLE (Bluetooth Low Energy) device and the GPS satellites. 

<img src="https://user-images.githubusercontent.com/25779097/178143845-a2e75932-0fc9-4ac6-b7b1-a472e934f261.png" alt="drawing" width="600"/><br>

The core of the application follows guideluines of the standard Xamarin-Forms framework. The MVVM-paradigm has been applied.
The UI of the App gets defined is the `Views`, whereas Business-Logic is handled in `Models` and `Services`. Binding of the data from the services to the UI as well as User-Interaction on different pages are handled within `ViewModels`.
The app gets instantiated as an `Application`-object. It (as well as the `AppShell`) is provided by the Xamarin-Forms framework. This object holds references to all of the services as static singletons. Every service takes care of its constrained tasks:

* **Settings**: Holds the current state of user settings (pollin intervals, etc.)
* **DevicesStore**: Holds the currently saved devices, as well as the globally *selected* device (gets then shown on e.g. MapSearchPage). Acts as an abstraction of the persistant database.
* **Bluetooth**: Responsible for managing BLE connections, RSSI-Polling, ...
* **Geolocation**: Responsible for getting GPS-coordinates

The `ViewModels` can access all of the (exposed) data from the services via calling the static singletons, e.g.
`App.Bluetooth.DoSomething()`. 

As this app saves latest locations of saved BLE-devices, a functionality of executing certain tasks periodically had to be implemented. This has been realized in the `UpdateService`, which is held by the central `App`-instance as well. It has access to all services of the app, and executes certain tasks (e.g. updating & saving latest locations of BLE-devices) in the background throughout the whole life-cycle of the app. It gets started when the app launches, and terminates only on the termination of the app.


## Technology Stack
### Smartphone App
• Programming language: C#, XAML<br>
• Android app: Xamarin Forms<br>
• iOS app: Xamarin Forms<br>
• Database: SQLite<br>

### Development
• IDE / Text editor: Visual Studio (recommended, not mandatory)<br> 
• Version control: Git<br>
• Build tools: GitHub Actions (CI / CD)<br>
• Bluetooth test devices: Arduino<br>
• Linter: SonarLint<br>


### Descriptions
**Xamarin Forms**: Xamarin Forms is a platform independent GUI solution based on Microsoft .NET. It compiles to a native application for each of the supported platforms.
The technology was a requirement of our stakeholder and enables the team to support both popular mobile platforms by writing a single application.<br>
**SQLite**: SQLite is the most prominent relational database used on mobile devices.<br>
**Visual Studio**: Visual Studio is an IDE developed by Microsoft and officially the only supported tool to develop Xamarin Applications with.<br>
**GitHub Actions**: GitHub Actions enables developers to automatically build, test, and deploy software projects hosted on GitHub via a CI/CD pipeline.


## RSSI-to-Meter calculation

### Formula

The distance estimation displayed on the Strength Search page is based on RSSI (Received Signal Strength Indication) values. We use the following formula to convert them into spatial distance in meters: 


```
distance = 10 ^ ( (txPower - RSSI) / (10 * e) )
```
> https://medium.com/beingcoders/convert-rssi-value-of-the-ble-bluetooth-low-energy-beacons-to-meters-63259f307283

Apart from the RSSI values themselves, this formula also depends on the txPower (or measured power) of the specific target device at hand and on a (more or less) constant environmental factor e. 

### txPower 

The txPower (or measured power) is defined as the RSSI value at exactly 1 meter distance. This value can be provided by the target device via the [txPower Characteristic](https://github.com/xabre/xamarin-bluetooth-le/blob/c349dafa32ff653b0253ab2ce93c7361bdd94df3/Source/Plugin.BLE.Abstractions/KnownCharacteristics.cs#L106) (0x2a07) of the [txPower Service](https://github.com/xabre/xamarin-bluetooth-le/blob/c349dafa32ff653b0253ab2ce93c7361bdd94df3/Source/Plugin.BLE.Abstractions/KnownServices.cs#L45) (0x1804), but may be inaccurate and need manual fine-tuning by trial-and-error, since it depends on the device's surroundings. (See https://stackoverflow.com/questions/36862185/what-exactly-is-txpower-for-bluetooth-le-and-how-is-it-used) 

We did a test series to determine sensible values for the txPower of our Arduino test devices with the following results: 

| Scenario \ Distance | Outdoors (a few meters away from a building) | Indoors (without walls in between) | Indoors (with walls in between) | Comments         |
| ------------------- | -------------------------------------------- | ---------------------------------- | ------------------------------- | ---------------- |
| 1 m                 | [-65, -70]                                   | [-65, -70]                         | (1 wall) [-75, -80]             | -> txPower ≈ -70 |

(RSSI measurements are quite volatile and heavily dependent on environmental factors, which is why the test results consist of number ranges, rather than specific numbers.)

In compliance with these results, we chose `-70`  as the default value for txPower in case the target device does not provide it via the aforementioned service and characteristic. 

### Environmental factor 

At a distance of 1 meter, the environmental factor e is irrelevant for the distance formula (because txPower and RSSI have the same value their difference is `0`, so any value for e, except 0, yields the same result of `10 ^ 0 = 1` ). So in order to find a reasonable value for the environmental factor e, the experiments were extended by RSSI measurements at different distances. Since the actual distance, the RSSI value, and a good estimation of txPower were known, these measurements could then be used calculate an estimation for the environmental factor by solving the base formula for e: 

```
e = ( (txPower - RSSI) / log_10(distance) ) / 10
```

The additional test results and according estimations were as follows: 

| Scenario \ Distance | Outdoors (a few meters away from a building) | Indoors (without walls in between) | Indoors (with walls in between) | Comments         |
| ------------------- | -------------------------------------------- | ---------------------------------- | ------------------------------- | ---------------- |
| 1 m                 | [-65, -70]                                   | [-65, -70]                         | (1 wall) [-75, -80]             | -> txPower ≈ -70 |
|                     | e irrelevant                                 | e irrelevant                       | e irrelevant                    |                  |
| 2 m                 | [-80, -90]                                   | [-70, -80]                         | (1 wall) [-75, -80]             |                  |
|                     | -> e ≈ [3.3, 6.6]                            | -> e ≈ [0.0, 3.3]                  | -> e ≈ [1.7, 3.3]               | avg(e) ≈ 3.0     |
| 5 m                 | [-85, -90]                                   | [-75, -85]                         | (2 walls) [-85, -90]            |                  |
|                     | -> e ≈ [2.1, 2.9]                            | -> e ≈ [0.7, 2.1]                  | -> e ≈ [2.1, 2.9]               | avg(e) ≈ 2.1     |
| 10 m                | [-85, -95]                                   | [-80, -90]                         | (3 walls) [-90, -100]           |                  |
|                     | -> e ≈ [1.5, 2.5]                            | -> e ≈ [1.0, 2.0]                  | -> e ≈ [2.0, 3.0]               | avg(e) ≈ 2.0     |
| Summary             | avg(e) ≈ 3.2                                 | avg(e) ≈ 1.5                       | avg(e) ≈ 2.5                    | avg(e) ≈ 2.4     |

In compliance with these results, we chose `2.5` as our estimation for the environmental factor e. But the high variation in values tells us that it is difficult to accurately estimate the distance based on RSSI values alone. 

### RSSI buffering 

This volatility of RSSI values during measurement also negatively impacts the user experience of the Strength Search. The distance values change so fast that that one almost can't read them. Decreasing the poll rate would result in outlier values (which occur quite often due to the inaccurate nature of these measurements) being displayed longer. Instead, we average RSSI measurements over time. 

The first version averages the last `N` RSSI values by storing them in a ring buffer. `N` is chosen dynamically depending on the rate at which RSSI values are being polled, so if fewer RSSI values are polled per second, `N` becomes smaller in order to keep up the responsiveness. This is the default behavior within the app. 

The second, more advanced version uses an exponentially moving average incorporating the GPS position of the device taking the measurements (i.e., the smartphone). It assumes the target device has a static position while only the device taking the measurements is moving. The idea is then to dampen the variation of RSSI values while the variation in GPS coordinates is low, treating changes in RSSI values as measurement inaccuracies. 
This is done by taking the formula for an exponential moving average: 

```
X_(t+1) = alpha * X_t + (1 - alpha) * Y
```

(where `Y` is a new value being added to the buffer `X`) and instead of setting the history factor `alpha` to a static value of, for example, `0.95`, as you usually do, adapting it dynamically: 

```
alpha = base_alpha + (1 - base_alpha) * beta * movement_factor
```

where `base_alpha` is a static value in `[0,1]`, for example `0.95`, and `beta` is a static value in `[0,1]` describing how strongly the non-history factor `(1 - alpha)` is dependent on GPS movement (so if `beta` is `1`, new RSSI values would have no impact at all on the buffer value as long as there was no GPS movement). 
The `movement_factor` describes how much movement in GPS coordinates there is in an inverted manner, so the more movement, the smaller the `movement_factor`. Since such movement can range from 0 to infinity but a value in `[0,1]` is needed and it should grow smaller with increased movement, it is mapped using this formula: 

```
movement_factor = e ^ (-variation * metersPerDegree / base_movement)
```

where `variation` is the change in degrees of Longitude/Latitude, `metersPerDegree` is how many degrees of Longitude/Latitide correspond to a meter and `base_movement` is a scaling factor saying how many meters of movement cause a reduction of the `movement_factor` by `e^(-1) = 1/2 ≈ 1/2.7`. 
`variation` is currently calculated simply via the Pythagorean theorem of the difference in Longitude/Latitude, which does not take spherical distortion into account, something which should be improved in the future. 
`metersPerDegree` is being calculated as two times PI times the radius of earth divided by 360 degrees. 
`base_movement` was empirically chosen as `10`, but perhaps more testing, which was not possible yet due to time constraints, could lead to a better choice. 
Overall, while we think `e^(-x)` is a suitable function to map movement from its range `[0,infty)` to `[0,1]` inverted, the nature of this `x` is where future adaptions of this procedure should begin. 

Since this method was added rather late in the development process and therefore not tested thoroughly, it is not the default behavior within our app, but it can be switched on in the Settings (via the option "Use GPS to improve RSSI / signal strength-based distance estimation."). 


## Testing

A short summary about how we integrated testing in this project.

### Overview
We applied several kinds of tests:

| Test                        | Time of Creation               | Implementation                                                                                                                                | Execution                                                                                                                  |
|-----------------------------|--------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| Unit-Tests (Business-Logic) | While Developing               | [Unit-Tests](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/tree/main/Implementation/FindMyBLEDevice.Tests)                     | Automated in our [CI/CD Pipeline](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/actions/workflows/test.yml) |
| ViewModel-Tests             | Towards the end of the project | [ViewModel-Tests](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/tree/main/Implementation/FindMyBLEDevice.Tests/ViewModelTests) | Automated in our [CI/CD Pipeline](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/actions/workflows/test.yml) |
| UI-Tests                    | Towards the end of the project | [UI-Tests](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/tree/main/Implementation/FindMyBLEDevice.UITests)                     | Manually executed on local device                                                                                          |
| Explorative-Tests           | Towards the end of the project | [Tests-Document](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/blob/main/Documentation/explorative_tests.md)                   | -                                                                                                                          |

### Detailed look on specific tests

#### Unit-Tests 

We test essential parts of our business-logic (Bluetooth connectivity, GPS-connectivity, local database) with Unit Tests. 
All implemented Unit-Tests can be found [here](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/tree/main/Implementation/FindMyBLEDevice.Tests).

##### Comments

We tried to always maintain a stable code-coverage on our services, aiming for at least 70%.

#### ViewModel-Tests

We insure correct values of ViewModel-states by implementing ViewModel-Tests.
All implemented ViewModel-Tests can be found [here](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/tree/main/Implementation/FindMyBLEDevice.Tests/ViewModelTests).

##### Comments

Every ViewModel is now covered with at least some tests. We had problems of identifying the *golden* amount of tests per ViewModel. ("When do you stop?"). This definitely presents an issue we (as the whole team) would have to work upon in the future, maybe via establishing some guideluines on this topic.

#### UI-Tests

The aim of the written UI-Tests is to verify a functioning connection between the ViewModels and the Views.
UI-Tests can be found [here](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/tree/main/Implementation/FindMyBLEDevice.UITests). 
**Attention**:
* They are **NOT** working in iOS as of now. We did not manage to get that running.
* As of now, there have been some radical changes in our UI, the tests have not been adapted yet.

#### Explorative Tests

We also added some User-Scenarios: features, we would like to see working seemlessly in our app.
We then proceeded to manually execute those by hand. This way, we can make sure everything works fine and we have the opportunity to make some change proposals.
Documentation about this procedure can be found [here](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/blob/main/Documentation/explorative_tests.md).

### CI/CD-Pipeline

We have implemented a CI/CD-Pipeline with *Github Actions*, which automatically gets triggered on pushes to specified branches.
It runs Unit- as well as ViewModel-Tests, automatically produces a Test-Coverage-Report, and builds our .apk.
The results (coverage-report and the .apk) are uploaded as artifacts to the respective pipeline-run.
The pipeline can be found [here](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/actions).
 
### Reflections

**How did we coordinate implementing tests?**

We just split up the source-files. Developers tried to cover one file at a time. If time was left, one could always add some other tests to additional files as well. We had no specific distribution. It rather was a cumulative effort.

**How did we track our progress?**

The mentioned Coverage-Reports are giving a good estimate at first glance on how far advanced we are.

**Upsides, Downsides, possible changes for potential future work?**

**\+** Flexible, adjustable to the time/prioritization-schedule 
**\-** No definite responsibilities, you often end up testing your own code

**Possible changes**: Change of general attitude: Interpret testing as an *essential* part of implementing features. Be prepared to spend a considerable amount of time and effort on testing, maybe it gets better integrated in the routine that way.