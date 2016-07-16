# Welcome to the ESP-8266 crash course (or how to make an internet of robots)


These workshops are designed to explore technology in a fun way. Beginners will benefit from seeing the insides of an application of a mechatronic device connected to the cloud. Programmers and hobbyists will have a chance to explore the coolest technology in the market by using the nodeMCU chip in an application. We will use Arduino IDE to program a micro-controller that was specifically designed for IOT. 

![nodemcu](https://raw.githubusercontent.com/todocono/nodemcu-workshop/master/pics/nodemcu.jpg)


These three separate workshops are designed to be complementary. If somebody only wants to come only to one of them it is fine, but the content of them will not repeat in the others. By the end of the third session, we will be assembling a small robot that is controlled via wifi both locally or remotely. 

We will use intensively programming and electronics but there will be code examples and samples to just copy. Materials include a nodeMCU, a protoboard and a set of servos and sensors that will allow to create a small living creature. 

工作坊介绍

该系列工作坊是为了让大家在乐趣中体验科技。初学者会学习到连接到云端电子设备的设计。懂编程的程序员和爱好者将会用到nodeMCU芯片来设计市场上炫酷的科技。工作坊中，我们也会用到 Arduino IDE来编写特别针对物联网的微控制器。

这三个分开的工作坊的课程设计是互补的。如果有人只能参加其中一个是允许的，但是三个课程的内容不会重复。在三个课程结束后，我们会做一个通过wifi链接小机器人，并且可以在本地和远程控制。

We will use intensively programming and electronics but there will be code examples and samples to just copy. Materials include a nodeMCU, a protoboard and a set of servos and sensors that will allow to create a small living creature. 

编程和电子将在工作坊里占很重要的一部分。对不会编程的人，我们也会提供编程例子和样品，以供复制。材料包括nodeMCU，面包板，一些舵机和传感器，用来做一些小的能动的机器人。





### Instructions for the Instructions

This is an experiment to see how can High Tech can be taught in a very short period. The workshop is designed to optimize the learning experience.

### 0 - First Setup of NodeMCU

If you are an instructor and you are planning to run a short workshop, you might want to flash all the boards with a demo firmware. FYI, we are working on this but we were not clever enough to think what will happen when 15 boards start at the same time. All of them with the same AP name. Some kids among us. Be patient. 


### 0.01 - Installation

- Your computer will not recognize your nodeMCU unless you install drivers for that. 

- If you have windows 10, you might not need to install anything.

- We are testing the tips for mac and windows at this page: http://kig.re/2014/12/31/how-to-use-arduino-nano-mini-pro-with-CH340G-on-mac-osx-yosemite.html

- If you have the unfortunate combination of a WCH340G driver and El Capitan OSX version, you might run into some trouble unless you perform a dark hack described here: http://www.microcontrols.org/arduino-uno-clone-ch340-ch341-chipset-usb-drivers/

- Solving computer problems is boring and frustrating. Be patient.

### 1 - First Session: Internet of Things (or "Networking 101")

I.O.T. Workshop structure:

1， Introduction to Internet of things and networking

2， Short demonstration of HTML and JavaScript in a Webserver and Over The Air updates

3， Create your own HTML code to be hosted in your ESP8266

4,  Control a physical object via a web page

5,  Update Over The Air (OTA) from your nodeMCU

物联网工作坊结构：

1， 物联网以及网络介绍

2， HTML以及 JavaScript展示以及在网页服务器中更新

3， 编写自己的HTML程序，并运用在你的ESP8266中

4,  通过网页控制实体物品

5,  从你的nodeMCU更新进度


![Session 1](https://raw.githubusercontent.com/todocono/nodemcu-workshop/master/pics/1.jpg)

### Topics discussed: 
IP, IPv6, DHCP, LAN, WAN, AP, STA, HTML, JS, CSS, <h a ref>



### Second Session: Robots (or "How micro-controllers work")

Robot Workshop structure:

1， Introduction to micro-controllers and definitions of robots

2， Short demonstration of sensors, actuators and software

3， Deploying a development environment

4,  Use code examples to experiment with the ESP8266 micro-controller

5,  Customize your own code and upload it to your nodeMCU

机器人工作坊结构:

1， 微控制器介绍和机器人定义

2， 舵机，执行器以及软件

3，编程环境部署

4, 用程序例子来试验ESP8266微控制器

5, 编写你自己的程序，并上传到你的nodeMCU

![Session 2](https://raw.githubusercontent.com/todocono/nodemcu-workshop/master/pics/2.jpg)

### Topics discussed: 
MCU, RAM, ROM, EEPROM, RTOS, ALU, SERIAL, ms, us, pinMode, digitalWrite, analogWrite, PWM, ADC, AnalogRead

### 3 - Third Session: Internet of Robots (or "Let's get creative")


Internet Of Robots Workshop structure:

1， Introduction to a new fun concept and explore others like artificial life

2， Discussion about where will it lead us in the future

3,  Mix everything used in two previous sessions 

3， Use local wifi to control your living creature from your mobile phone or computer

物联网机器人工作坊:

1， 引入新的有趣的观念并且体验其他的人造生物

2， 讨论未来的人类的生活

3,  把前两单元的课程结合起来 

4， 用本地wifi通过手机和电脑控制你的机器人

![Session 3](https://raw.githubusercontent.com/todocono/nodemcu-workshop/master/pics/3.jpg)


### Topics discussed: 
SERVER, CLIENT, RFTP, HTTP, REQUEST, WS, JS


### 4 - User Code Diagram (or "Where do I write... ")

ESPbotino, available at https://github.com/GUOJI/ESPbotino allows you to flash your MCU and connect to the local WIFI. It will then enter to a local HTML file that updates the MCU at a flashy speed through websockets. All you need to do is open the local page called loop.html. We made a local copy on this repo, situated at the directory ESPbotino on the master branch.

![User Code Diagram](https://raw.githubusercontent.com/todocono/nodemcu-workshop/master/pics/4.jpg)



### 5 - Materials needed

You will need a nodeMCU board and some goodies to connect to it. Mostly because we are trying to make a physical world digitally connected. Or a digital world physical. We made from monkeys that express their happiness to robots that patrol. It's up to you what to create. Here is a list of our particular workshop.

![Materials Needed](https://raw.githubusercontent.com/todocono/nodemcu-workshop/master/pics/5.jpg)

### 6 - Software needed

 * Text editor (recommended) http://atom.io

 * Portable Arduino 1.6.8 bundled with websockets and ESP 2.3.0 w/data upload  http://kodingkreators.com/files/arduino-nodemcu-WIN.zip

 * Portable Arduino 1.6.8 bundled with websockets and ESP 2.3.0 w/data upload  http://kodingkreators.com/files/arduino-nodemcu-OSX.zip

 * Chrome browser or similar https://www.google.com/chrome/



### 7 - Wiring diagram for the nodeMCU

You can connect wires like this diagram or try other combinations. Known issues are:

 * pins SDx are actually tricky for beginners
 * AD0 is calculated for a 1 volt input and it is the only pin you can perform analogRead()
 * D8 can be used with a servo. But if it's used with an LED, after a restart the device won't boot up again unless the LED is disconnected.

![Wiring Diagram](https://raw.githubusercontent.com/todocono/nodemcu-workshop/master/pics/9.jpg)



### 8 - Pictures of different setups

Setup with servos

![Setup with servos](https://raw.githubusercontent.com/todocono/nodemcu-workshop/master/pics/6.jpg)

Mech kit ready for NodeMCU

![Mechanical goodies](https://raw.githubusercontent.com/todocono/nodemcu-workshop/master/pics/7.jpg)

Setup with DC motors

![Setup with DC motors](https://raw.githubusercontent.com/todocono/nodemcu-workshop/master/pics/8.jpg)




### 9 - Additional Resources

 * Documentation about the Arduino IDE with ESP8266 https://github.com/esp8266/Arduino#documentation
 * Excellent video game to explain HTML code https://eraseallkittens.com/en/play/ 
 * THE forum to ask and learn about ESP8266 http://esp8266.com
 * Arduino has a nice reference page for it's language: https://www.arduino.cc/en/Reference/HomePage

### 10 - Credits

Let us know if you are interested in spreading the impact of technology. May be you would like to edit this, be part of the team or improve this project. Just send an email to todocono [at] gmail.com

* Rudi Cossovich - idea, content & material preparation 
* Jack Guo Ji - idea & software
* Ivan Grokhotkov - ninja tips about how to use Arduino & ESP
* Aven Le Zhou - content, material preparation and testing
* Paul Wong - how not to die installing a driver