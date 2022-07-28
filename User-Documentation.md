🏁 Final Status 🏁: July 27, 2022 | Version: 4

# Introduction
With this user documentation we want to enable our users to **operate with our product successfully**. Of course, we hope that our app will be self-explanatory and intuitive for the most part. However, should any ambiguities arise, we would like to resolve them with the help of the following sections. 

# Overview
Based on the requirements provided by our customer, we identified the following **core features** of our app. 
|Main Features|1. Manage Device|2. Strength Search|3. Map Search|
|--|--|--|--|
|Description|User can display BLE devices that emit Bluetooth signal. He is also able to scan for new devices and save these permanently with an individually assigned name in the app. When a previously saved device emits a signal, a small circle lights up green. |When the user wants to find his BLE device in his near surrounding, the Strength Search feature can be used. Based on the strength of the signal that is received by the smartphone of the user, a blue circle increases or decreases. The user is also informed when no signal is received by the app. | With the help of geolocation feature, the user can see on a map the last known GPS coordinate of his lost BLE device. The user can then navigate to the local maps app of the smartphone to start a navigation to the desired destination of the BLE device.|
|Sample user problems|▶️ User wants to see overview of his BLE devices<br> ▶️ User wants to access known BLE devices quickly <br> ▶️ User wants to scan new devices in current surrounding |▶️ User can´t find his BLE device in his house and wants to navigate to it<br> ▶️ User wants to know when his device is in close range or out of range|▶️ User has lost his device and wants to see on a map where exactly he lost it<br> ▶️ Smartphone doesn´t receive a Bluetooth signal, so the user wants to switch to Map Search|


## 1. Start screen of the app
|Screen 01.1|Screen 01.2|Screen 01.3|
|--|--|--|
|<img width="300" alt="image" src="https://user-images.githubusercontent.com/74047429/180857007-8ca3e048-7fb5-4de8-b4cb-3873cb4062cb.png">|<img width="300" alt="image" src="https://user-images.githubusercontent.com/74047429/180857459-43429c9b-ef8a-4e08-a02a-c78e07a19fc8.png">|<img width="300" alt="image" src="https://user-images.githubusercontent.com/74047429/180857739-31c89c9d-e0ae-48b2-a593-b56a866f8814.png">|


▶️ When you open the app on your device, the following screen appears **[Screen 01.1]**<br>
▶️ The two central buttons allow you to switch to one of the two main features<br> 
▶️ In this case, you have not yet selected a device as indicated by the button with the text "NO DEVICE SELECTED!"<br>
▶️ You can do so by clicking the button<br> 
▶️ The tab bar at the bottom also allows you to jump to the respective functionalities as well as to the settings<br> 
▶️ On the top right corner you have the opportunity to ask for help by clicking on the question mark<br>
▶️ As soon as you have clicked on the question mark, a screen-specific information is displayed **[Screen 01.2]** <br>
▶️ In this case, additional information for the welcome screen is provided<br>
▶️ The app also informs you if you have certain functionalities of your smartphone not activated, that are required in order for the app to work properly **[Screen 01.3]**<br>
▶️ Having enabled the listed services, the popup won´t appear again <br>



## 2. Manage devices
|Screen 02.1|Screen 02.2|Screen 02.3|
|--|--|--|
|<img width="300" alt="image" src="https://user-images.githubusercontent.com/74047429/180858399-34c390fd-bb51-486c-a476-7623df2bb288.png">|<img width="300" alt="image" src="https://user-images.githubusercontent.com/74047429/180859034-9c36f1f6-6fb9-4fb8-830d-444b7a1518d4.png">|<img width="300" alt="image" src="https://user-images.githubusercontent.com/74047429/180859212-0f1b0170-723d-4318-bd87-92e35b077858.png">|

▶️ When you click on the button "NO DEVICE SELECTED! > CLICK TO SELECT A DEVICE <" on **[Screen 01.1]**, you are forwarded to the following screen **[Screen 02.1]**<br>
▶️ This page provides an overview of your saved devices and you can scan for available devices in your surrounding<br>
▶️ By clicking on the button "SCAN FOR AVAILABLE DEVICES", all devices are displayed that are currently emitting a BLE signal **[Screen 02.2]**<br> 
▶️ The loading circle next to "Available Devices" indicates that the app is currently searching for devices<br>
▶️ By clicking on a listed device, you can change its default name if desired and save it in order to store it permanently under "Saved Devices" **[Screen 02.3]**<br> 
▶️ In this case, you didn´t change the default name of the device <br>
▶️ The small dot on the left of the device indicates if the device is currently emitting a bluetooth signal. If yes, the dot turns green, if no, it remains grey.<br> 
▶️ You can click on the gear wheel to edit the label of the device or delete the device from the "Saved Devices" section<br>
▶️ The original name of the BLE device is always listed below the individually assigned name with a smaller font size<br> 


## 3. Strength Search
|Screen 03.1|Screen 03.2|
|--|--|
|<img width="300" alt="image" src="https://user-images.githubusercontent.com/74047429/180859646-66b7d90b-0392-40dd-bdd6-2c0ffe0eac6c.png">|<img width="300" alt="image" src="https://user-images.githubusercontent.com/74047429/180859692-7817cebd-f1e0-419a-9b66-273bdd33f122.png">|

▶️ When you navigate to the Strength Search, the following screen appears **[Screen 03.1]**<br> 
▶️ If the BLE device is in range and emitting a signal, the app connects to the device after some seconds<br>
▶️ As indicated by the text, if the connection is not possibly after a few seconds, you may be out of range or your device may be turned off and no bluetooth signal can be received<br>
▶️ As soon as a signal is received, the current distance to your device is displayed **[Screen 03.2]**<br>
▶️ You can find more information regarding our mapping from received signal to a meter value [here](https://github.com/amosproj/amos2022ss05-find-my-hearing-aid/wiki/Design-Documentation#rssi-to-meter-calculation)<br>
▶️ The varying circle indicates wether the user is moving closer or further away from the device<br> 
▶️ The button below the circle again provides the name of the current device and allows the user to change it by clicking it

## 4. Map Search
|Screen 04.1|Screen 04.2|Screen 04.3|
|--|--|--|
|<img width="300" alt="image" src="https://user-images.githubusercontent.com/74047429/180859448-06329ecf-879d-4b63-a80b-81e9ee480e77.png">|<img width="300" alt="image" src="https://user-images.githubusercontent.com/74047429/181172651-e91a5f67-511f-414b-8cfd-59ed717a18c9.png"> | <img width="300" alt="image" src="https://user-images.githubusercontent.com/74047429/181172752-a4618bbf-ef30-4aac-af47-d95aa4a584f7.png">

▶️ When you navigate to the Map Search, the following screen appears **[Screen 04.1]**<br> 
▶️ The red pin indicates the last known GPS location where the device was emitting a bluetooth signal<br> 
▶️ You can click on the red pin to display additional information about the GPS coordinate **[Screen 04.2]**<br>
▶️ The "OPEN IN MAPS" button allows you to switch to the operating system specific maps app<br> 
▶️ You can also navigate to the maps app and start a navigation by clicking on the two buttons next to the "OPEN IN MAPS" button<br>
▶️ You can zoom in or out by clicking on the "+" and "-" button<br>
▶️ The button in the top right corner of the map centers the direction of the map<br>
▶️ The blue circle displays the current location of the smartphone<br> 
▶️ As soon as a bluetooth signal is received by the device, a pop up is displayed that prompts you to switch to the Strength Search feature of the app **[Screen 04.3]**<br>




## 5. Settings
|Screen 05.1|Screen 05.2 |
|--|--|
|<img width="300" alt="image" src="https://user-images.githubusercontent.com/74047429/181172987-8189652f-007b-4c59-9861-44671b625629.png">|<img width="300" alt="image" src="https://user-images.githubusercontent.com/74047429/181172929-6ed170ee-5fd7-422f-bfd7-5a6e4b658445.png">


▶️ When you navigate to the settings, the following screen appears **[Screen 05.1]**<br> 
▶️ Here you can customize the app according to your personal preferences<br>
▶️ With "List devices without an advertised name in the devices scan" you can decide to also show BLE devices that have a name that does not allow conclusions to be drawn about the respective device<br>
▶️ You can also decide to list devices even if the received signal is very weak, thus the device is very far away <br>
▶️ You can change the time intervall for the Strength Search. Increasing the milliseconds will update the circle radius and the respective meter value less frequently <br>
▶️ You can decide to include the current GPS-coordinate of the smartphone in the Strength Search in addition to the received RSSI signal from your BLE device <br>
▶️ You can also change the time intervall for the Map Search. Increasing the milliseconds will update the last known location of your BLE device less frequently <br>
▶️ With the two buttons you can reset your customized settings to the default settings and you can delete all listed BLE devices from the section "Saved Devices" **[Screen 02.3]**<br>
▶️ In addition to personal customization, we provide more information regarding security, help and about **[Screen 05.2]**

