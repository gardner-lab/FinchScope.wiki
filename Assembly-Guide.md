## FREEDOMSCOPE MICROSCOPE ASSEMBLY GUIDE
Welcome to the FeedomScope Assembly Guide. Follow the steps below to insert the lenses and filters into the microscope housing, to construct your microscope.

  Before you start, make sure you have everything on the [Parts List](https://docs.google.com/a/bu.edu/spreadsheets/d/1X6249HvX6Zhh-KnQvc4uEf_1f7gnXYBuc04Sh4Ooo6Y/edit?usp=sharing) and have printed out the all the necessary [3D Printed Parts](https://github.com/WALIII/FreedomScope/tree/master/FinchScope/DesignFiles/FinchScope)



Microscope Assembly Guide:
![ScreenShot](images/im02.png)

``
Assembly Note 1: Due to the softness of the printed housing compared to the lenses and filters, it is common that inserting these components scrapes solid material into the light path. Care should be taken that this debris are removed with compressed air or tweezers before sealing the microscope body
``


``
Assembly Note 2: The filters should be secured with clear, non-fluorescencnt dental acrylic, or with Formlabs black 3D printed resin, cured with a 405nm laser pointer.
``


### CMOS WIRING

While the choice of CMOS is flexible, We prefer using the MC900A- pictured below:
![ScreenShot](images/1gc.jpg)

We also use the mezzapede connectors to link microscopes to wireless backpacks, and to flex or test cables. Here is an image of what they look like:
![ScreenShot](images/mezapede.png)

Looking from the top down, the CMOS should be wired as follows:
![ScreenShot](images/CWG.png)


Once the female connector is soldered onto the CMOS, increase the support by adding hot glue underneath the connector and the CMOS.

the left outer-most pin is reserved for a secondary component control, like a second LED ( for multi-channel imaging), accelerometer, pressure sensor, or other custom component.

### TEST CABLES

Test Cables link the DAQ Box to the Microscope. In principle, these can be used as tethers for awake, behaving animals. It is often practical to have several, robust test cables ready at the bench for quick testing of microscopes.

![ScreenShot](images/im05.png)

 In songbirds, we use small [custom flex cables](https://github.com/WALIII/FreedomScope/tree/master/FinchScope/FlexCables)  from the active commutators. [Active Commutators](https://docs.google.com/a/bu.edu/spreadsheets/d/1X6249HvX6Zhh-KnQvc4uEf_1f7gnXYBuc04Sh4Ooo6Y/edit?usp=sharing) 


### WIRELESS CMOS WIRING


Wireless functionality is designed to be an add-on to the microscope- so there should nothing needs to be changed on the microscope itself, and scopes can be used interchangeably with test cables, commutators, of wireless add-ons.

The Wireless Adaptor is simple, and consists of a IR sensor, wireless transmitter, and battery. The choice of Battery and transmitter are flexible, but we have listed our preferred designs in the [Parts List](https://docs.google.com/a/bu.edu/spreadsheets/d/1X6249HvX6Zhh-KnQvc4uEf_1f7gnXYBuc04Sh4Ooo6Y/edit?usp=sharing)

![ScreenShot](images/im04.png)
