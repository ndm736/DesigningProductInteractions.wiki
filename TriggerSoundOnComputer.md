The sound will be played in the program Processing. Download Processing from [https://processing.org/download](https://processing.org/download)  

Install the sound library from Sketch -> Import Library... -> Manage Libraries... Search for Sound and select Sound. Install, then close and reopen Processing. Try the example Keyboard in Examples -> Libraries -> Sound -> SoundFile. Run the sketch and press a key to play a sound. Note the sound files are in a folder called data in the folder of the sketch.  

The following sketch is a little simpler, and plays only one sound when the letter 'a' is pressed. The sound file is from [Halloween Sound Effects](https://free-loops.com/halloween-sound-effects.php).

```py

import processing.sound.*;

SoundFile file;

// Define a variable to store the randomly generated background color in
int backgroundColor[] = {255, 255, 255};

void setup() {
  size(640, 360);

  // Create a Sound renderer and an array of empty soundfiles
  file = new SoundFile(this, "laugh.wav");
}

void draw() {
  background(backgroundColor[0], backgroundColor[1], backgroundColor[2]);
}

void keyPressed() {

  boolean validKey = true;

  switch(key) {
  case 'a':
    file.play(1.0, 1.0); // rate, amp
    break;

    // no valid key was pressed, store that information
  default:
    validKey = false;
  }

  // If a new sample playback was triggered, change the background color
  if (validKey) {
    for (int i = 0; i < 3; i++) {
      backgroundColor[i] = int(random(255));
    }
  }
}
```

The following sketch plays the same sound when the letter 'a' is pressed, and when 'a' is received over a serial port. The trick is knowing the name of the serial port, a list of available ports is printed when the sketch first runs.  

```py

import processing.sound.*;
import processing.serial.*;

Serial myPort;  // Create object from Serial class
int val;      // Data received from the serial port

SoundFile file;

// Define a variable to store the randomly generated background color in
int backgroundColor[] = {255, 255, 255};

void setup() {
  size(640, 360);
  
  print(Serial.list());
  
  String portName = Serial.list()[2];
  myPort = new Serial(this, portName, 9600);

  // Create a Sound renderer and an array of empty soundfiles
  file = new SoundFile(this, "laugh.wav");
}

void draw() {
  background(backgroundColor[0], backgroundColor[1], backgroundColor[2]);
  if ( myPort.available() > 0) {  // If data is available,
    val = myPort.read();         // read it and store it in val
    println(char(val));
    if(char(val)=='a'){
      file.play(1.0, 1.0); // rate, amp
    }
  }
}

void keyPressed() {

  boolean validKey = true;

  switch(key) {
  case 'a':
    file.play(1.0, 1.0); // rate, amp
    break;

    // no valid key was pressed, store that information
  default:
    validKey = false;
  }

  // If a new sample playback was triggered, change the background color
  if (validKey) {
    for (int i = 0; i < 3; i++) {
      backgroundColor[i] = int(random(255));
    }
  }
}
```

