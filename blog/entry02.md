# Entry 2
##### 12/14/26

### Content
After writing the first blog, I have been improving the learning on my tool, **Flutter**! Most concepts in Flutter have amazed me, but some concepts like `padding` and `elevatedButton` are similar to _HTML_. They have similar functionality as HTML, but different formats, as in Flutter, the functionality is the same as creating an app/web-page for the user. Here are some code snippets that I've been exposed to and tinkered with: (I will explain what each code produces)

```js
appBar: AppBar(
    title: Text('App Title'),
    ) // AppBar (Navbar)
    
BottomNavagationBarItem(
label: 'Home',
icon: Icon(Icons.home)
)
BottomNavagationBarItem(
label: 'Settings',
icon: Icon(Icons.settings)
)
```
This code produces a navbar (or navigation bar) on the android simulator (a side component) that works like a phone. The navbar is titled `App Title` and is on the bottom of the screen with icons named `Settings` and `Home`, like most apps (Google classroom, Uber). 
(I haven't learned how to make these icons functional yet). 

```js
body: Text ('Here is a text displayed'), 
```
Basically self-explanatory, this code displays text in the app for readability. Can use filler words as reference to make the coding experience easier/tester. 

What if I wanted to make the buttons clickable for more user interactivity/interface? The code below will show the basic layout in Flutter:  

```js
child: ElevatedButton(
  onPressed: () {},
  child: const Text('Click'),
) // Elevated button with the word "click"
``` 
First, we need to make the `ElevatedButton` the child element, and declare it by coding it inside the parent, which is just `button` class. This code makes the buttons clickable, making it much more interactive towards users. 

Lastly, since creating buttons and text has a default `(0,0)` coordinates, you will need to move them eventually to make room for bigger content that I will hopefully learn after writing this blog. To move text and buttons, we need to go back to **CSS**! We need to use padding, similarly to move stuff in a webpage. Here is the code below to move things like text:

```js
Padding(
  padding: const EdgeInsets.only(left: 50, top: 20),
  child: ElevatedButton(
    onPressed: () {},
    child: const Text('Click me'),
  ),
)
```
In this example, we are moving the button 50 _pixels_ from the left and 20 _pixels_ from the top.

#### Winter-Break Goals 



### EDP (Engineering Design Process)





[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)
