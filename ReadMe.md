# README

# [Wind-Waves]

------

### Technologies

* JavaScript
* React

------

### [Live Link](https://phillllymon.github.io/Wind-Waves/)
------
Wind & Waves is a simulator for practicing the basic skills of sailing a small boat. You can also use it so explore the physical forces that allow a sailboat to work.

------
### How to Use
------

![Front Page](https://github.com/phillllymon/checkMatey/blob/master/app/assets/images/windWaves.png)

To try out Wind & Waves, you can use the live link at the top of this page. If you want to host it yourself, download this repository and open index.html in a browser.

------
### Features
------
Boat Controls:

Using the keys WASD, the user can control the boat's rudder and the sail. The rudder will be turned right by D and left by A, and the rudder's position is shown on the top-down boat control diagram. The sail is controlled by either loosening the main sheet with W, or tightening the main sheet with S.
--explain how loosening the sheet may not put the sail out
--pic of controls diagram


Wind indicator:

The wind direction is always from the top of the screen, indicated by the arrow marked "True Wind." There is also a moving arrow of the same color that travels along with the boat, showing the direction of the apparent wind. The apparent wind is the direction and strength of the wind that the boat would feel, and is calculated by subtracting the boat's movement vector from the true wind vector. For example, in this picture, the true wind is from the top of the screen, and the boat is traveling left. The apparent wind vector is diagonal, pointing down and right, as shown here:
![App Wind](https://github.com/phillllymon/checkMatey/blob/master/app/assets/images/appWind.png)
```js
      
```

------
### Code Examples
------
Below are some code snippets:

* modular physics model - foil, boat, model, display
* animation frames - recalculate like FEA

```js
      
```

Contributors:

Parker Harris
