🚧 Status: June 8, 2022 | Version: 1

# Introduction
In this section, we will explain our underlying architecture. 
> **Please note** that the design of our system is likely to change as our project proceeds. 

## Runtime Components
|Figure|Description|
|--|--|
|<img src="https://user-images.githubusercontent.com/74047429/172584484-82d6183b-c13e-4b15-9bb5-662afb4c08ba.jpg" alt="drawing" width="4000"/>|To obtain the functionalities described in the [user documentation](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/wiki/User-Documentation), the project is divided into the following runtime component. The core part is the “Find my BLE device” application. The supportive platforms are either Android or iOS. The smartphone communicates with BLE devices via Bluetooth. The application can save at least two Bluetooth devices. In order to show your current location and save the latest position of your BLE device the app uses the smartphones internal GPS antenna to receive the current location.|



## Code Components
<img src="https://user-images.githubusercontent.com/74047429/172585135-ba3c4c21-c3fb-4e21-83b7-a86afad199e9.jpg" alt="drawing" width="600"/><br>
Our App is based on the Xamarin Framework, which allows us to build for both, Android and iOS devices. It uses the respective software-interfaces of the OS to communicate to a BLE (Bluetooth Low Energy) device and the GPS satellite system. The App itself consist of three parts:<br>
The **core component** contains the core functionality and manages the communication between all other components.<br>
The **BLE device database** is used to permanently store information about selected BLE devices, most importantly their label and the location they were last connected at.<br>
The **GUI component** either displays information gathered from the previous components, or guides the user in finding one or multiple specific BLE device(s).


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