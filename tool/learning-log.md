# Tool Learning Log

## Tool: **Flutter**

## Project: **RNG Game**

### 10/19/26:
* Flutter is mostly an app-oriented coding engine.
  * It uses widgets (which are the building blocks)
    * This includes **Title bars, buttons, navigation**, etc. 
    * Only really works on _Windows_ and _iOS_. 
  * Flutter includes **debugging tools**.
* Commands like `flutter doctor` is important for tool setups.
  * `create` -> command to create a new project
  * `run` -> use this to run your projects
  * `test` -> used to test and debug your app
  * `build` -> Needed to build a finalized version of your app. 
```java
void main() {
  runApp(const MainApp());
}
```
* The main function is the **entry point** to any _Dart_ program.

### 11/3/26:
* To use Flutter in _Windows_, The first step is to download "Andriod Studio Emulator" to see the "phone" digtialy on the app as you code. (Make sure to download the latest version to code smoothly)

  * After, require the VS Code Studio to act as the coding terminal for the Flutter app (downloaded already)

  * Need extensions to code easily to check bracket endings & colored. (Not required)

  * Download XCode & Andriod Emulator (The main reason: they both support Flutter with easier navagation)

* To make an app, you need the Command terminal built on the computer to access/create the Flutter terminal (In Android Studio)  

  * `Scaffold` and `MaterialApp` widgets are the most important for building a **Flutter** app.

    * Both are needed to build an app. (Basically the skeleton of the code) 
* THE VIDEO THAT I'M CURRENTLY [WATCHING](https://www.youtube.com/watch?v=CD1Y2DmL5JM). The section that I'm up to -> `32:34` - `45:22`. 

### 11/20/26
* After successfully setting up Flutter in my **IDE**, it is finally time to showcase some **code/concepts** that I have learned in this [video](https://www.youtube.com/watch?v=CD1Y2DmL5JM) -> `45:30` - `1:23:40`.

  * Coding an app is way more complex then you think. Here are some things I needed to know first before coding 
    
    * Firstly, the "main" coding **file** in order to code the whole app is called "`main.dart`". That is the inner-body.

    * All widgets are **REQUIRED** to have capital letters or else there will be _multiple_ errors

    * The widgets need arguements (basically just parameters) to declare a function for itself. 
  
  * Some code to implement a "banner" (just a navbar) in the app:
  
  ```js
  appBar: AppBar(
      title: Text('App Title')
      ) // AppBar (Navbar)
  ```
* Next learning log, I will show how to make the bottom navbar (with home & settings), which takes more time to make. It requires image icons to upload from files in your computer

### 11/26/26
After the last learning log, I've been invested into watching this video for the past couple weeks. By the way, the name of the video is **Flutter Tutorial For Beginners in 3 hours**. It's exactly _3:15:32_ long. The video link is [here](https://www.youtube.com/watch?v=CD1Y2DmL5JM). 

  * The method to making content inside the middle of the app is simple. The code is similar to HTML, as we need a `body` to write the code in order for text to appear inside the app. Here is an example:
  ```js
  body: Text ('Here is a text displayed'), 
  ```
This directly adds text in the app, but the layout is in **top-left** corner. Same thing with _HTML_, we need to use `margins`, `padding`, and `text-align` to align the text. (We will learn this later in the video. 

* As I stated, there are multiple steps into making a bottom nav-bar. One-by-one:
  * Write `bottomNavagationBar: bottomNavagationBar()` to declare one
  * Under, state `items: [BottomNavagationBarItem]` to add the icons in the navbar.
  * After-Result:
  <br>
  
  ```js
  BottomNavagationBarItem(
  label: 'Home',
  icon: Icon(Icons.home)
  )
  
  BottomNavagationBarItem(
  label: 'Settings',
  icon: Icon(Icons.settings)
  )
  ```
<br>

Next time, I will show you how to make clickable **buttons** to help make the app "responsive". (**I never mentioned this, but Flutter uses HTML, CSS, Javascript and Java all in one**)!

### 12/6/26
This week, I have learned how to make buttons in Flutter, an important _piece of the puzzle_ of creating an app to make it "**interactive**" to users. 

* Some things to know about creating a button: 

  * The order to create a button is similar to how HTML functions. 

  * There is a **body** class
    * The button belongs as a "child" trait, so it needs to be inside the body in order to function. 

  * The code for making a simple clickable button is: 
  ```js
  child: ElevatedButton(
    onPressed: () {},
    child: const Text('Click'),
  ) // Elevated button with the word "click"
  ```
  - This button is also centered in the screen as default, so we need to adjust it using margins and padding (coming soon).

To get it out of the way, to make variables (simple), it's in _Java_ format:

  ```java
  String buttonName = 'Click';
  ```
Next time I will show you how to manipulate variables to make the app more reactive. 

(Btw, here is the video stopping point **time-stamp** -> `1:34:55`)

### 12/12/26
Here is the time stamp I've finished on after writing the previous **learning log**: (`1:35:00`-`2:03:22`)

This section talks about "**columns**" and how to shift the clickable buttons around, so it aligns with the screen's display for _phones_.

The point of columns is to help the app become "_readable_" (in terms of design) to the user. In order to implement this into Flutter, we need to look back at the **buttons** code to modify it. To shift the buttons, we need to use `height` and `width`, similarly to CSS (Cascading Style Sheets)

```js
Padding(
  padding: const EdgeInsets.only(left: 50, top: 20),
  child: ElevatedButton(
    onPressed: () {},
    child: const Text('Click me'),
  ),
)
```
This example uses padding to change the position of the button in the app. To explain in more detail, the button shifts 50 `pixels` from the left and 20 `pixels` from the top. 

By the way, there is secret code that I haven't mentioned that makes the shifting process much faster. The `MainAxisAlignment.center`,  `MainAxisAlignment.start` and `MainAxisAlignment.end`. 

* The `.start` starts the alignment
* The `.center` processes the alignment
* The `.end` ends the alignment

Next learning log, I will show you how to use `row` widget and `double.infinity`. 

<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
