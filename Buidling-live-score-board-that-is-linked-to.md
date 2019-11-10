This part discusses the web application and its communication with the hardware discussed in [Buidling scale playground model with LED tiles](https://github.com/TjitskeFranx/Wheely5/wiki/Buidling-scale-playground-model-with-LED-tiles)' and in '[Bluetooth detection code ](https://github.com/TjitskeFranx/Wheely5/wiki/Building-a-beacon-wheelchair-recognition-circuit-with-the-HC-05-Bluetooth-module-and-Arduino)'.

[!] Despite long hours put in by our team as well as the tech-support staff members, this part of the prototype could not be made working successfully. The staff believed the issue was with our `Rasberry Pi` but could not tell for sure. The following explanation both explains our code that ''should have' tackled the server's communication with the hardware, as well as our `data-simulation code` that was built to replace it. Further recommendations of how to solve this issue can be found [here](https://github.com/TjitskeFranx/Wheely5/wiki/How-to-build-the-prototype#reccommendations)

//show architecture

### What it does
This part should visualise the score between the two competing teams.
//show picture

# The code
## The Server
This part will be responsible for the communication between different languages

### Setting up the server
First, the right libraries need to be installed on your pc:
```
from flask import Flask, render_template, request
from flask_socketio import SocketIO, emit

### Import required libraries
from dotenv import load_dotenv
import os
import serial
from threading import Thread
load_dotenv()
```
Then we set up the `Flask` server and the `SocketIO app`
```
app = Flask(__name__)
app.config['SECRET_KEY'] = 'secret!' # not actually needed
socketio = SocketIO(app) #init socketIO 
````
Now we can setup the channels that broadcast the data we need to the web application code.
```
@app.route('/')  # what to load
def hello_world():
    return render_template('score_test.html') # the html code you want to run

@socketio.on('json') #just a convention thingy about structures. channel that handles communication
def handle_json(json):
    print('received json: ' + str(json)) #debug print thing
    emit('json', json, broadcast=True) #to al connected channels

@socketio.on('serial')
def handle_distance(json):
    print( float(json['serial'])) #serial channel

if __name__ == '__main__':
    socketio.run(app, host='0.0.0.0', debug=True)  # this just runs the server on your ip adress
````
If this server script is ran (by running `python script_name.py` in your directory) you can see you webapplication on an internet browser on `http://localhost:5000/` or others can see it on `http://''your_ip_adress:5000/''`.

### The part that connects to arduino
So.. this part did not work in the end but it ''should have''. Read the commands for explanations. Just make sure the `bautrate` matches the Arduino and the serial port is connected properly.
```
# This example shows how to establish a connection
# with the DCD HUB using the credentials of a thing,
# and start reading the serial port to transfer the data.

# This is a typical case for a Python transferring data
# from an Arduino-like device.

# Import required library
from dotenv import load_dotenv
import os
import serial

# The thing ID and access token
load_dotenv()

# Start reading the serial port
ser = serial.Serial(
    port = os.environ['SERIAL'],
    baudrate = 38400,
    timeout = 2)

# Read the next line from the serial port
# and update the property values
def serial_to_property_values():
    # Read one line
    line_bytes = ser.readline()
    # If the line is not empty
    if len(line_bytes) > 0:
        # Convert the bytes into string
        line = line_bytes.decode('utf-8')
        print(line)
        # Split the string using commas as separator, we get a list of strings
        #values = line.split(',')
        # Use the first element of the list as property id
        #property_id = values.pop(0)
        # Get the property from the thing
        #prop = my_thing.properties[property_id]
        # If we find the property, we update the values (rest of the list)
        #if prop is not None:
            #prop.update_values([float(x) for x in values])
        # Otherwise, we show a warning
        #else:
            #print('Warning: unknown property ' + property_id)

while True:
    serial_to_property_values()
```

## The web application itself
### The html
The html looks like a normal html file but make sure to link your files correctly in the correct folders.
```  
<link rel="stylesheet" href="{{ url_for('static', filename='css/score_test.css') }}">
  <script src="{{ url_for('static', filename='js/score_test.js') }}" language="JavaScript"></script>
  <script src="{{ url_for('static', filename='js/resetAll.js') }}" language="JavaScript"></script>
  <script src="//cdnjs.cloudflare.com/ajax/libs/socket.io/2.2.0/socket.io.js"
        integrity="sha256-yr4fRk/GU1ehYJPAs8P4JlTgu0Hdsp4ZKrx8bDEDC3I="
        crossorigin="anonymous"></script>
  <script src="//cdnjs.cloudflare.com/ajax/libs/socket.io/2.2.0/socket.io.js"
        integrity="sha256-yr4fRk/GU1ehYJPAs8P4JlTgu0Hdsp4ZKrx8bDEDC3I="
        crossorigin="anonymous"></script>
````
Then add an extra scrip that handles the communication with the FLASK server. This parts will need to be changed in order to work but it should form a foundation at least:
```
  <script type="text/javascript" charset="utf-8">
            var socket = io();
            socket.on('json', function(msg, cb) {
            });
            socket.on('serial', function(json_str) {
              const json = JSON.parse(dist_str);
              console.log(json);
              console.log(json.data);
              if (json.data !== undefined) {
                alert(json.data);
              //  document.getElementById("myBar").= json.distance;
              }
            });
  </script>
````
Oke.. with this out of the way, we can code the web application. This is more self-explanatory: we will create different `div-elements` that contain the score-bars, time-ellements and annotations. 
```
<body bgcolor=#1b1d20>
  <div class="time-element">
    <div class='circle-time-container'>
      <div class='circle-time'>
          <div id='time'>...</div> # this contains the time and will be updated
      </div>
    </div>
    <div id='timeUnderscript'>Time untill next game</div>
  </div>
<div class="score-container">
  <div id="teamAbarFrozen"></div>
  <div id="teamAbar"></div>
  <div id="teamBbar"></div>
  <div id="teamBbarFrozen"></div>

  <div id='teamTextContainer'>
    <h1 id="teamAtext">team A</h1>
    <h1 id="teamBtext">team B</h1>
  </div>
</div>
</body>
````
### The css
The css is fairly striaghtforward and contains no suprises. You can check the code [here](https://github.com/TjitskeFranx/Wheely5/tree/master/web/static/css)

