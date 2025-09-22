# FULL STACK COURSE 2023

1. [REACT MasterClass Course Material - HERE](#react-js-masterclass)
   - • React MasterClass 2023 [Video](https://youtu.be/6l8RWV8D-Yo)
   - • Assignment Solutions [Video](https://youtu.be/u6zQ9yhIg4o)
2. [NODE MasterClass Course Material - HERE](#node-js-masterclass)
   - • NODE 2023 [Video](https://youtu.be/ChVE-JbtYbM)
3. [Redux MasterClass Course Material - HERE](#redux-js-masterclass)
   - • REDUX 2023 [Video](TODO)

# React JS MasterClass

Hi, This is course page of CoderDost Youtube Channel React JS 2023 Course [Video Link](https://youtu.be/6l8RWV8D-Yo),

### How to use this code :

#### You can download code in 2 ways :

1. **Git Commands**
   - use `git clone`
   - checkout branch according to Chapter number `git checkout react-1`
   - run `npm install` inside the root directory before running the code

2. **If you are not comfortable with git, directly download the branch as Zip.**
   - Choose branch related to the Chapter e.g. react-1
   - run `npm install` inside the root directory before running the code

# React JS Series

## Chapter 1 - Introduction to React & Setup

• Assignment 1 : If we delete node_modules. How to run our app again successfully ?
• Assignment 2 : How to remove double console.logs from React ? [ it is not needed in real life to remove them, its just an assignment problem ]. [ Hint: Some special Component at top level is of App is causing it ]. We explore more about - why this is needed in later videos.

### Special Assignments ==============

• Assignment 3 : Create a Page with multiple React Apps. Both React Apps should be independent of each other.
• Assignment 4 : Try to build a react app using other toolchains like Vite

### Related Videos :

1. De-structuring Assignment : [Long Video](https://youtu.be/sNhqFofQhFs) | [Object De-structure Short Video](https://youtube.com/shorts/H3MKXE69_c8) | [Array De-structure Short Video](https://youtube.com/shorts/ONGyMq49kZY)
2. Import/Export : [Long Video](https://youtu.be/7P5JUMc1cI4) | [Short Video](https://youtube.com/shorts/sUUOSWlwfM8)

## Chapter 2 - Components - JSX and Props

• Assignment 1 : Create a simple React app for RESUME Builder. It will be static website. You have to make components like Resume as top level and under it - Skills, Education, Experience etc as components. All resume data will be under 1 big JavaScript object like which you can us in components via props. You can fix the number of items in Skills, Education, Experience or any section. Example you can say that only 3 experience items is allowed.

```javascript
resume = {
  experience : [{ year:2012, company:'xyz', role:'something' }],
  education:[],
  skills : ['react js', 'node js']
  ...
}
```

You can choose any simple HTML layout and convert it to React Components

Example Link : [Resume HTML](https://codepen.io/emzarts/pen/OXzmym)

### Special Assignments ==============

• Assignment 2 : Create a Parent Component called Border which can provide some CSS border to any component nested into it. [Hint : You will need to use children props here `<Border> <Component> </Border>`

### Related Videos :

1. De-structuring Assignment : [Long Video](https://youtu.be/sNhqFofQhFs) | [Object De-structure Short Video](https://youtube.com/shorts/H3MKXE69_c8) | [Array De-structure Short Video](https://youtube.com/shorts/ONGyMq49kZY)
2. Import/Export : [Long Video](https://youtu.be/7P5JUMc1cI4) | [Short Video](https://youtube.com/shorts/sUUOSWlwfM8)
3. Spread Operator : [Long Video](https://youtu.be/X4Iv0TBHDQ4) | [Short Video](https://youtube.com/shorts/5dBZGyXutx8)

---END OF REACT COURSE------

# Node JS MasterClass

Hi, This is course page of CoderDost Youtube Channel NODE JS 2023 Course [Video Link](https://youtu.be/ChVE-JbtYbM)

### How to use this code :

You can download code in 2 ways :

1. **Git Commands**
   - use `git clone`
   - checkout branch according to Chapter number `git checkout node-1`
   - run `npm install` inside the root directory before running the code

2. **If you are not comfortable with git, directly download the branch as Zip.**
   - Choose branch related to the Chapter e.g. node-1
   - run `npm install` inside the root directory before running the code

NOTE : Code for React JS app is available in final code node-12 branch in folder react-app. It can be used in previous chapters also like chapter-8 etc (however it's the final code, so step-wise code is not available for React, However one can follow the tutorial and make it , sorry for inconvenience)

## Chapter 1 - Introduction to Node, NPM, Package.JSON

### [[ Chapter Notes ]]

• Node JS installation from official site nodejs.org - use only LTS versions
• Use terminal / command prompt to check installation : `node -v` `npm -v`
• VS Code installation directly from code.visualstudio.com site
• Use VS code terminal to run commands
• Node REPL interface can be used directly by typing `node` in terminal / command prompt . Use `Ctrl+D` to exit interface. Use `CTRL+C` to exit terminal
• Running any JavaScript file from node using `node filename.js`
• Modules are basic containers in Node/JavaScript system. 1 file can be one module in Javascript.
• Two type of Module Systems in node JS are - CommonJS module and ES Modules.

**CommonJS Module**
```javascript
//lib.js
exports.sum = function(){}
//index.js
const module = require('./lib.js')
module.sum();
```

**ES Module**
```javascript
//lib.js
export {sum}
//index.js
import {sum} from './lib.js'
```

• FileSystem Module(fs) is one of core modules of Node

------------END OF COURSE---------------------

# MERN STACK PROJECT IDEAS

## 1. Resume/Profile Create Web application

An online resume generator application will able to generate resume for students and professional based on their input data. We will have options of downloading the resume or hosting the resume on a particular URL (which user can share). Users will be able to choose between many Template designs for their resume. User data will be stored in database and can be edited later on.

• User Login (Social Logins)
• Saving user info using validated forms
• HTML/CSS based templates to design different style of resumes
• PDF generation of completed resume
• Providing link on online resume of a person (HTML version / PDF version)

## 2. Online Tic Tac Toe

Tic Tac Toe is quite ubiquitous popular game. We have a 3 x 3 grid with traditional cross and circle notation. However playing tic tac toe with a distant friend connected via social media is a dream come true.

• Connect with friends via social media
• Real-time multiplayer gaming using WebSocket
• Game state management
• Score tracking and leaderboards
