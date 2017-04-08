# Android App which will run on a phone/table

 * Implement a small set of voice commands to control Volumio
   * [CMU Sphinx](http://cmusphinx.sourceforge.net/wiki/tutorialandroid)
   * [API.AI](https://api.ai/) with [SDK](https://github.com/api-ai/apiai-android-client)
 * Voice commands are adapted into Volumio WebSocket calls
   * [Autobahn|Android](http://autobahn.ws/android/)

# Plugin for Volumio, running on Udoo

* Light control API
  * Node.js plugin contacts internal Arduino via serial
    * [node-serialport](https://github.com/EmergingTechnologyAdvisors/node-serialport)
  * Arduino controls lights
    * [DMX](http://playground.arduino.cc/Learning/DMX)
    * [Artnet Arduino](https://github.com/natcl/Artnet)