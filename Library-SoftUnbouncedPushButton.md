This library was made to manage the unbouncing of push buttons.<br/>
You can have more information in this [study](https://github.com/ClementOrtiz/meross-mkr1010/wiki/Study-of-unbounced-treatment-for-sending-button).

This push button is needed in the SCS.ino application to send ON or OFF query to the smart plug following this wiring :<br/>
![wiring](https://github.com/ClementOrtiz/meross-mkr1010/raw/master/docs/pictures/boutonSchemaSansCondo.png?raw=true)

More informations about "why a button bounced?" on this following [wiki](https://github.com/ClementOrtiz/meross-mkr1010/wiki/Study-of-unbounced-treatment-for-sending-button).<br/>

----------------------------

## Mainly
An official library already exists on Arduino web site called [Bounce2](https://playground.arduino.cc/Code/Bounce/).<br/>

So why don't use it?<br/>
The anwser is simple, firstly, I've founded it after creating this library!<br/>
But after learning how to use it to maybe replace mine by this one... I've found that my implementation was easy-use than the official one.<br/>

## How does it work?
### Instanciation
You need to instanciate an object, maybe in global part as you can use it anywhere you need.<br/>
You have 3 constructors :
- `SoftUnbouncedButton( int pinNumber )`
- `SoftUnbouncedButton( int pinNumber, bool initialState  )`
- `SoftUnbouncedButton( int pinNumber, bool initialState, long pollingInterval )`

Where :
- `pinNumber` define the Arduino number of the pin where the button is connected to
- `initialState` define if the button is on ON or OFF state when we start the application (OFF by default)
- `pollingInterval` define the "waiting time" before the library return the new state of the button (and so avoid bounce)

By empiric testing, for the push button that I have, 20 (ms) was a good waiting time/polling interval.

### Pin declaration
This library let you manage how you want to define your Arduino Pin.<br/>
This library doesn't define any `pinMode()` or any pull-up resistor.<br/>

You need to do it in the `Setup()` function.<br/>
`pinMode( inputPin ,INPUT);` to define that the pin is an input.<br/>
`digitalWrite( inputPin ,HIGH);` is you want to define a pull-up resistor.<br/>

### Using library
This library offers 2 ways to retrieve button information<br/> 
A simple one that return just the button's state called `getUnbouncedState()`.<br/>
And an other one that return a "switch state" called `getSwitchState()`.<br/>

For thoses examples, the button is an "normally open" one. When button is not pushed, no voltage is applyed to the pin.<br/>

With `getUnbouncedState()` you'll simply receive `false` when the button is up and `true` when the button is down/pushed.

With `getSwitchState()` you'll firstly received the value that you have define by the `initialState` if you use the 2nd and 3rd constructors (assumed it's `false`), or `false` by default when you use the 1st constructor.<br/>
When the button is pushed... you'll still read the same value (`false` in our example).<br/>
But when the button is released, you'll read `true` till the button is pushed and released an other time.<br/>
As this, the readed value switch only when the user push and release the button.

What do you need in your source?<br/>
_In global part :_
> #define BUTTON_PIN 20                  // define your Button pin number<br/>
boolean onOff = false;                 // Store the plug state (false = OFF by default)<br/>
SoftUnbouncedButton button(BUTTON_PIN, onOff, 20); // instanciate the button <br/>

_In Setup() function :_
> pinMode( BUTTON_PIN, INPUT ); // define that the button's pin is an input

_In Loop() function :_
> button.getUnbouncedState(); // To retrieve the hardware state<br/>
button.getSwitchState(); // To retrieve the "logical" state (switching as explains before)


## How does it work ... inside!
Main work is on the `getUnbouncedState()`<br/>
This is this function that waits for an electrical front and launch a timer till the polling interval is reach.<br/> 
When polling interval is reached, if the button state still changed, it return the new value.<br/>
When polling interval isn't reached, the function still return the old value.<br/>
As this, this function **isn't blocking the code** waiting that timer reached the polling interval.<br/>
![poll](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/pollingInterval.png)<br/>

![gus](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/getUnboucedState.png)

Now that we have a clear information about button's changed status, we can add an advanced feature that switch a logical state when user push down and release the button.<br/>
To do this, I've added a function called `getSwitchState()`, initialised by default with `false` value (but can be changed with the rigth constructor). <br/>
Each time user push down and up the button, this value switch from `false` to `true` and reversly.<br/>

![gss](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/getSwitchState.png)
