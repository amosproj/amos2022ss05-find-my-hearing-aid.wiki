🚧 Status: June 8, 2022 | Version: 1

# Introduction
With this user documentation we want to enable our users to **operate with our product successfully**. Of course, we hope that our app will be self-explanatory and intuitive for the most part. However, should any ambiguities arise, we would like to resolve them with the help of the following sections. 
> **Please note** that the name of the features, the related functionality as well as the GUI will evolve as the project proceeds.

# Overview
Based on the requirements provided by our customer, we identified the following **core features** of our app. 
||Feature 01|Feature 02|Feature 03|
|--|--|--|--|
|Feature|![Manage_Device](https://user-images.githubusercontent.com/74047429/172404179-f1bfe786-f076-49a9-b497-d9f0e6174900.png)|![Signal_strength](https://user-images.githubusercontent.com/74047429/172404213-a1ded2b3-cbc1-40ac-8320-66e8e15350a3.png)|![Geolocation](https://user-images.githubusercontent.com/74047429/172404260-3d53aa10-d6ce-435b-8652-5a7f64690abb.png)|
|Description|User can display BLE devices that emit Bluetooth signal. He is also able to store these devices with an individually assigned name in the app. User is also able to Scan for new devices. When previously assigned devices, "saved devices" are within signal range, a green hint is displayed |When the user want to find their BLE device in its near surrounding the Signal Strength feature can be used. It indicates the distance change with a changing circle and displays on top the current distance in meters. It also shows the user whenever they are not receiving a signal or are in immediate environment. | With the help of geolocation feature, the user can see on a map where the BLE device is located at the time of the last signal receive.|
|Sample user problems|▶️ User wants to see overview of his BLE devices<br> ▶️ User wants to access known BLE devices quickly <br> ▶️ User wants to scan new devices in current surrounding |▶️ User can´t find his BLE device in his house and wants to navigate to it<br> ▶️ User wants to know when their device is in close range or out of range|▶️ User has lost his device and wants to see on a map where lost it|


## 1. Start screen of the app with menu
|Screenshot|Description|
|--|--|
|<img src="https://user-images.githubusercontent.com/74047429/172574248-c3d377b7-33b4-42f9-b1f1-22b2264cfdf8.jpeg" alt="drawing" width="370"/>|▶️ When you open the app on your device, the following screen appears<br> ▶️ At the moment, this screen shows only the default page of Xamarin<br> ▶️ Improvements on the start screen will follow shortly<br> ▶️ By clicking on the burger menu, the menu of our app unfolds|
|<img src="https://user-images.githubusercontent.com/74047429/172575137-0187dc15-57a2-4365-b043-469cca13804f.jpeg" alt="drawing" width="370"/>|▶️ At the moment, the app menu shows 5 menu items<br> ▶️ **About**: Start screen of the app; _further development needed here_<br> ▶️ **Devices**: This item navigates you to our feature "Manage device"<br> ▶️ **StrengthSearch**: This item navigates you to our feature "Signal strength"<br> ▶️ **MapSearch**: This item navigates you to our feature "Geolocation"<br> ▶️ **Settings**: This item navigates you to our settings. At the moment, this is a placeholder for future development|


## 2. Manage devices
|Screenshot|Description|
|--|--|
|<img src="https://user-images.githubusercontent.com/74047429/172576536-62a302bd-e643-4972-bea8-7bf5cff74f23.jpeg" alt="drawing" width="370"/>|▶️ When you navigate to "Devices", the app asks for data access needed for the feature<br> ▶️ You have to click on "OK" for the feature 02 to work|
|<img src="https://user-images.githubusercontent.com/74047429/172577077-d01bbf5a-d2cf-44e0-bc28-67eb506fb6de.jpeg" alt="drawing" width="370"/>|▶️ In addition, you have to enable GPS for the feature 03 to work|
|<img src="https://user-images.githubusercontent.com/74047429/172577859-b58663f3-5f74-46d3-bf9b-493cbd8112dd.jpg" alt="drawing" width="370"/>|▶️ After clicking on the button "SCAN FOR AVAILABLE DEVICES", all bluetooth emitting devices are displayed<br> ▶️ By clicking on a listed device, you can change its name and it is now listed unter "Saved Devices"<br> ▶️ Note: Changing the name functionality is currently in development, therefore no screenshot|
|<img src="https://user-images.githubusercontent.com/74047429/172581290-f26bfda7-b069-4496-872b-2c2efda64d39.jpg" alt="drawing" width="370"/>|▶️ Having changed the name of the listed BLE device, it now appears with the new name in the upper area<br> ▶️ The original name of the BLE device is still listed above with a smaller font size<br> ▶️ The button to the right of the device navigates the user to the signal strength feature |


## 3. Signal strength
|Screenshot|Description|
|--|--|
|<img src="https://user-images.githubusercontent.com/74047429/172581517-f4e36eb2-5ece-4ce2-af50-93e8eb7e52e5.jpg" alt="drawing" width="370"/>|▶️ Having clicked on the respective button next to the device, the user is navigated to the StrengthSearch<br> ▶️ At the bottom of the screen, you see the currently selected device<br> ▶️ The circle with the dark blue border changes based on your distance to the emmitting BLE device<br> ▶️ This helps to navigate to the lost BLE device<br> ▶️ Note: No further functionalities or covering of exceptions implemented yet|




## 4. Geolocation
The Geolocation feature is not yet implemented. 
