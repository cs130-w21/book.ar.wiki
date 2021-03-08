## How to Install
### On Android
Connect an Android phone to the computer and follow the instructions to enable USB debugging: https://reactnative.dev/docs/running-on-device

```bash
$ git clone https://github.com/cs130-w21/book.ar.git
$ cd book.ar/BookAr
$ yarn install
```

In two separate terminals, run the following commands:
```bash
$ yarn android
```
```bash
$ yarn start
```
### On iOS

Please follow the following guide on launching React Native apps in iOS: https://reactnative.dev/docs/running-on-device

## How to Use
1. Register through Firebase authentication with your email address. You can also input your preferences to personalize what recommendations you receive. 

<img src="https://user-images.githubusercontent.com/43871876/110190031-30cac300-7dd6-11eb-8ce4-2bd4f6788f12.png" width="256">


2. Use the navigation bar to view the Home, Select, or Profile screen

<img src="https://user-images.githubusercontent.com/43871876/110189079-c82e1700-7dd2-11eb-8161-d2c9ed092285.jpg" width="512">


3. On the Select screen, you can choose to take a picture or submit an image from your gallery. Be sure the image clearly displays the book title(s). 
<img src="https://user-images.githubusercontent.com/47306691/110232761-a4eb9080-7ed4-11eb-9fac-fd4d3e9c9f43.jpg" width="256">

Recommended books will be displayed in the lower portion of the screen.

4. The home screen displays a list of recommended books, and books that you are currently reading.

<img src="https://user-images.githubusercontent.com/47306691/110232872-496dd280-7ed5-11eb-9046-75f8df550dfc.jpg" width="256">
<img src="https://user-images.githubusercontent.com/47306691/110232902-9e114d80-7ed5-11eb-844f-2e84981b9aac.jpg" width="256">
<br/>

You may click on these books to add them to your reading list or ignore them.

5. Books will be placed into your currently reading. You may then click on the book again to select whether you liked the book.

<img src="https://user-images.githubusercontent.com/47306691/110233070-622ab800-7ed6-11eb-8b4b-ac2a2b930d6d.jpg" width="256">
<img src="https://user-images.githubusercontent.com/47306691/110233081-7b336900-7ed6-11eb-8b30-c4d04da988bb.jpg" width="256">
<br/>

6. The Profile Screen gives the user the ability to sign out or update genre preferences.

<img src="https://user-images.githubusercontent.com/47306691/110233103-a918ad80-7ed6-11eb-9fd0-663b6667fc57.jpg" width="256">



## Notes
**The current version of React Native has a timer warning issue on android. The app functions perfectly fine, but if you want to fix on user side:**
1. Navigate to your node_modules/react-native/Libraries/Core/Timers/JSTimers.js file.
2. Look for the variable MAX_TIMER_DURATION_MS
3. Change its value to 10000 * 1000









