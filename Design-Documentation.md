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
To be filled in Sprint 13 --> Issue #255