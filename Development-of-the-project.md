## Backlog
The backlog is in the issues section of the project.

## Directions of development (>1.1.0)
There are a few things that requires different approach and direction to make Involt exist and become more popular:

* **Bluetooth low energy** support now is **not efficient and causes many errors**. The main problem is the fact that there are **too many workarounds** and it was successfully tested only on one device (using cordova and developing only on mobile may cause headaches for people who are not familiar with it). Other problem is the fact that still I can't include desktop support. The Bluetooth LE should be included when there is web bluetooth API completed. Before that, **existing early beta will be depreciated.** _The main thing in LE is low power consumption, small size of (sometimes multiple at once) devices and IOS support. I think that for prototyping with Arduino and derivatives you will probably not use these features because most Arduino devices actually works like Serial communication packed into characteristics making them no different than BT 2.0 SPP which works better with Involt and is cheaper at all._
* **The consistency between desktop and mobile is one of most important thing.**
* Involt is changing its directions in technical development. **Instead of pushing the BT LE support, the online support will fit all of needs in making it outside of Chrome and consistent on desktop and mobile** (and it's easier to maintain). With online support this will be true prototyping like websites **without any barriers**. I think I will start with **UNO WIFI** and **Adafruit Feather M0 WiFi w/ATWINC1500** or **Arduino Yun** and its Bridge Library (and later - ESP, mkr1000 etc.). _ESP8266 is in my opinion not an option on start because it requires from user (ux/interaction designers) to learn additional language and will likely deters them from using the framework._ This is the project main milestone for now.
* After adding web support, I will try to actively promote the project or even gain some partnerships.
* With online support some changes in setup and structure might be required.
* The layout features will be depreciated and reduced only to basic pagination (for chrome apps that requires single page layouts). This may return in future releases.
* If online version will be a success, there is possibility to make Involt extended version as SaaS and add hardware (online) interactions in existing layout (or build a new one) in browser (or standalone app). Now this is the only long term goal. 
_Personally making a UI for Involt is great case for my portfolio so the concept might be designed earlier than development._
* Again, some changes in CSS may occur - cordova doesn't handle shadows well and the UI kit must be simplified. Maybe some responsive styles are great idea.

## Previous goals (1.0.9, mostly done)
* Involt should support Chrome **Bluetooth** API. DONE
* Involt + Phonegap Build + Bluetooth LE = **easy mobile prototyping**. DONE WITH BT 2.0
* One of the main feature of Involt is **fast prototyping**. Prepare Involt for prototyping and make it simpler with additional wireframing features. DONE
* Add support for more specified hardware like displays, shields etc. NOT NECESSARY/DONE
* The **Chrome mobile apps (Cordova)** are still in development but there is a possibility to support bluetooth API. With Chrome mobile apps support it's possible to create mobile-ready framework without changing from Chrome to Cordova manually. TECHNICALLY DONE FOR PHONEGAP CHROME API PLUGINS
* Make the project work **online** with Arduino YUN as Internet of Things solution. (or ESP8266)
* Make the project outside of the Chrome Apps. NODE-WEBKIT, DONE