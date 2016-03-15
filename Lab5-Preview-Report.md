# **Lab 5 Serial Data Capture with Web Integration**

# Topics
* Accelerometers 
* Web framework like ruby on rails, django, etc.

# Accelerometers 
* **Introduction**

   Single- and multi-axis models of accelerometer are available to detect magnitude and direction of the proper acceleration, as a vector quantity, and can be used to sense orientation (because direction of weight changes), coordinate acceleration, vibration, shock, and falling in a resistive medium (a case where the proper acceleration changes, since it starts at zero, then increases). Micromachined accelerometers are increasingly present in portable electronic devices and video game controllers, to detect the position of the device or provide for game input.

* **Related parts of our lab**
   
   In this lab,we will use a 3-axis accelerometer named FRDM-KL25Z to capture data.In order to connect it to our boards and Ubuntu PC,we need to do series of preparation work.First,we will prepare working directories and packages for ssh access and httpd server.Then,we will use ssh to login Nitrogen6X through Ethernet,since ssh is more flexible than kermit.Next,we will  learn the serial communication protocols by running the example communication programs on both Nitrogen6X and Ubuntu PC.After that,we will setup an httpd server on Nitrogen6X.Finally,we use the serial protocol on the host to obtain sensor data from the board.
* **Questions about the topic or our lab**
  
   Nothing
# Web framework like ruby on rails, django, etc.

* **Introduction**
   
   A web framework (WF) or web application framework (WAF) is a software framework that is designed to support the development of web applications including web services, web resources and web APIs. Web frameworks aim to alleviate the overhead associated with common activities performed in web development. For example, many web frameworks provide libraries for database access, templating frameworks and session management, and they often promote code reuse.Though they often target development of dynamic websites they are also applicable to static websites.
   
   **Ruby on Rails**, or simply Rails, is a web application framework written in Ruby under MIT License. Rails is a model–view–controller (MVC) framework, providing default structures for a database, a web service, and web pages. It encourages and facilitates the use of web standards such as JSON or XML for data transfer, and HTML, CSS and JavaScript for display and user interfacing. 
    
      **Django** is a free and open-source web framework, written in Python, which follows the model–view–controller (MVC) architectural pattern.It is maintained by the Django Software Foundation (DSF), an independent organization established as a 501 non-profit.

* **Related parts of our lab**

  We can use them to make dynamic figures about the data we have captured and show them on the web.
* **Questions about the topic or our lab**
 
   nothing