🚧 Status: July 12, 2022 | Version: 2

# Introduction
In this section, we will explain the underlying architecture of our app **Find my BLE-Device**. 

## Runtime Components

<img src="https://user-images.githubusercontent.com/74047429/172584484-82d6183b-c13e-4b15-9bb5-662afb4c08ba.jpg" alt="drawing" width="600"/>

To obtain the functionalities described in the [user documentation](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/wiki/User-Documentation), the project is divided into the following runtime components. The core part is the “Find my BLE device” application. The supportive platforms are Android and iOS. The smartphone communicates with BLE devices via [Bluetooh Low Energy](https://www.bluetooth.com/de/bluetooth-resources/intro-to-bluetooth-low-energy/). The application can save multiple BLE devices. In order to show your current location and save the latest position of your BLE device(s), the app uses the smartphones internal GPS antenna to receive the current location.

## Code Components

<img src="https://user-images.githubusercontent.com/74047429/172585135-ba3c4c21-c3fb-4e21-83b7-a86afad199e9.jpg" alt="drawing" width="600"/><br>

Our App is based on the Xamarin Framework, which allows us to build for both, Android and iOS devices. It uses the respective software-interfaces of the OS to communicate to a BLE (Bluetooth Low Energy) device and the GPS satellites. The App itself consists of three parts:<br>
The **core component** contains the core functionality and manages the communication between the other components.<br>
The **BLE device database** is used to permanently store information about selected BLE devices, most importantly their label and the location they were last connected at.<br>
The **GUI component** either displays information gathered from the previous components, or guides the user in finding one or multiple specific BLE device(s).

## Structure within the app's core component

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

## RSSI - Meter calculation
To be filled by Leo. 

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