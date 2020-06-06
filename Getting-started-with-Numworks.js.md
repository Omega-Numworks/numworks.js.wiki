Numworks.js is very simple and intuitive to use.

## Connecting to the calculator

There are two ways to connect to the calculator, either by using WebUSB's auto detect feature or by manual connection.

### Auto detection

```js
var calculator = new Numworks();
calculator.autoConnect(function() {
  // Do stuff...
});
```

`autoConnect` will try to detect a Numworks calculator every seconds. You can use `stopAutoConnect` to make the loop stop.

### Manual connection

```js
var calculator = new Numworks();
calculator.detect(function() {
  // Do stuff...
}, function(error) {
  // Handle errors.
});
```

This code should be called in an event handler, such as a click handler.

### Combining both method

Both methods can be combined, making life easier for the user.

```js
var calculator = new Numworks();
calculator.autoConnect();

function someEventHandler(e) {
  calculator.detect(function() {
    calculator.stopAutoConnect();   // We are connected, stop auto connect.
    // Do stuff...
  }, function(error) {
    // Handle errors.
  });
}
```

## Accessing data from the calculator.

Now that we are connected to the Numworks calculator, we can do stuff with it (YAY!)

### Determining the model

The function `getModel` can be used to determine the model of the connected Numworks. It either returns `0100` or `0110`.

### Getting information about the software

`getPlatformInfo` can be used to get information about the software installed on the Numworks. It returns an object, formatted as follows :

```js
{
  "magik": true, // Wether or not the software is valid, based on a magic number. If false, the rest of the structure is absent.
  "oldplatform": false, // Wether or not the software is considered as old (< Epsilon 11). This is primarely used by the parser itself to know where to read data.
  "omega": { // This part of the data is related to the Omega fork of Epsilon.
    "installed": true // Wether or not Omega is installed on the Numworks. If false, the rest of the Omega structure is absent
    "version": "1.19.2", // The version of Omega detected on the calculator.
    "user": "M4x1m3" // Username written in the system. "" if none.
  },
  "version": "13.0.0", // The version of Epsilon installed on the calculator.
  "commit": " 651abf9", // The ID of the commit of the OS
  "storage": {
    "address": 165467, // Address of the script storage
    "size": 65535 // Size of the script storage
  }
}
```