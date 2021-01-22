# DOCUMENTATION

Welcome to Super Farmer wiki.

## Table of content:
1. [About Super Farmer](#asu)
    1.	[About](#about)
    2.	[Rules](#rules)
    3.	[Manual](#manual)
2. [Development info](#dev-info)
    1.	[Installation](#install)
    2.	[Running application](#run)
    3.	[Code rules](#code-rules)
    4.	[Naming Convention](#naming)
    5.	[Testing](#tests)
    6.	[Pull Requests](#pr)
    7.	[Comments](#comments)
3. [Additional information and links](#bonus)
    1.	[Stack](#stack)
    2.	[Helpful links](#links)

## About Super Farmer<a name="asu"></a>

### About<a name="about"></a>

Super Farmer is a board game designed by Karol Borsuk, professor of Warsaw University, in Warsaw in 1943. The game is for 2 to 4 players, which will compete to became the greatest breeder. To achieve this victory, you have to be first to acquire at least one rabbit, sheep, pig, cow and horse. You also have to protect your herd from threats like fox and wolf. With help comes two dogs, small that protects from fox, and big, that protects from wolf. Players should have at least 7 years.

### Rules<a name="rules"></a>

Game is split into rounds, and each split into players turn, which split in two phases. 1st phase is trading phase, where player can make one exchange with player or bank. Exchange is restricted to global rules. 2nd phase is breeding phase, where players throws two 12 edge dice and breed animals, that have been shown. For each pair of animals on dices and in your herd of these kind, you get new one of its kind from bank. However, if dice will show fox, you have to discard all rabbits in your herd, and if it will show wolf, you have to discard all animals except horse. You can prevent these loses, if you have dog in your herd. Small dogs prevent from fox effect, big dogs prevent from wolf effect.

### Manual<a name="manual"></a>

Game will be available <a href="https://front-znad-zatoki.github.io/super-farmer">here</a>. Shortcut of all windows.

## Development info<a name="dev-info"></a>

### Installation<a name="install"></a>

To install this application, you have to install Git and Node.js on your machine. After that use `git clone https://github.com/Front-znad-zatoki/super-farmer.git`, enter downloaded directory and use `npm i` to install application.

### Running application<a name="run"></a>

After you have installed application, call start:dev script or simply use `npm run start:dev` in your command line in super-farmer directory. Application will be available on 127.0.0.1:8765

### Code rules<a name="code-rules"></a>

Write your code in a clear and understandable for everyone way. Remember about Clean Code, SOLID, DRY and KISS rules. Keep each component in separate file.

Don’t style by tags or ID, use classes. When you write CSS remember about right order: 

1. Position, 
2. Box modeling, 
3. Rest. 

And remember to write a test before you start writing a method. While writing a test keep FIRST rules.

Push changes at least at the end of day, commit changes after you have finished some part of your task.


### Naming convention<a name="naming"></a>

Use pascal case in reusable components (i.e. `MenuButton`), and camel case in typescript filenames and class/method/variable names (i.e. `getRandomAnswer`).

### Testing<a name="tests"></a>

We are using jest as our main testing tool. For E2E testing we will use cypress. To run all tests run script from IDE or type `npm run test` in console. Also you can check coverage of our code by typing `npm run test:cov`. Do not test plain objects and get/set methods.

### Pull Requests<a name="pr"></a>

Don’t commit to develop or main branches. Create an individual branch for every bug/feature. Follow that naming convention:
> `<type of issue>/#<number of issue>-<name referring to issue title>`

Create branch from up-to-date develop branch. Before creating pull request merge your branch with develop and resolve eventual conflicts. Remember to format your code with format script (`npm run format`) and push changes to origin. In every PR should be at least to reviewers, where one of them should be Techlead or someone indicated by him. In pull request description write closes #<number of issue>. 

### Comments<a name="comments"></a>

Write `// FIX:` and `// TODO:` with short description, if you have to wait for other part to be finished or you have to solve some problems, it will help to understand problem and allow other member of team to help you solve it. Try to write your code clearly, so there will be no need of more comments (unless you have to name variable or method with 100 character name). 

## Additional information and links<a name="bonus"></a>

### Stack<a name="stack"></a>

* SCSS
    * BEM
* HTML
* TypeScript
* Parcel
* Lodash
* Jest

### Helpful links<a name="links"></a>

TDD: https://www.samouczekprogramisty.pl/test-driven-development-na-przykladzie/

OOP: https://mansfeld.pl/programowanie/zalety-i-wady-oop/

BEM: http://getbem.com/

SOLID: https://www.digitalocean.com/community/conceptual_articles/s-o-l-i-d-the-first-five-principles-of-object-oriented-design

DRY: https://thevaluable.dev/dry-principle-cost-benefit-example/

KISS: https://devisha-singh.medium.com/the-kiss-principle-in-software-development-everything-you-need-to-know-dd8ea6e46bcd

FIRST: https://hackernoon.com/test-f-i-r-s-t-65e42f3adc17

Clean Code: https://medium.com/mindorks/how-to-write-clean-code-lessons-learnt-from-the-clean-code-robert-c-martin-9ffc7aef870c
