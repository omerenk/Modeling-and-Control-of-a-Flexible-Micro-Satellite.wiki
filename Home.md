DEMETER (Detection of Electro-Magnetic Emissions Transmitted from Earthquake Regions) is a micro-satellite operated by the CNES (French National Centre for Space Studies) and devoted to the investigation of the ionospheric disturbances due to seismic and volcanic activity. It was launched on June 29, 2004 on a quasi sun-synchronous circular orbit with an inclination of about 98! and an altitude of about 700 km. It notably observed an increase in ultra low frequency radio waves in the month before the 2010 Haiti earthquake. Scientific operations ended on December 9, 2010.

In addition to the central body and the solar panels, DEMETER is composed of 4 long flexible appendices oriented in di↵erent directions and fixed at different positions distinct from the center of gravity.

![Figure 1: DEMETRE micro-satellite](https://github.com/omerenk/Modeling-and-Control-of-a-Flexible-Micro-Satellite/blob/master/images/f1_DEMETER_Micro_Satellite.PNG)

During the mission, four different modes with specific requirements can be operated: acquisition and safehold mode, coarse transition mode, normal mode and orbit control mode. The scientific mission is performed during the normal mode. It requires accurate pointing and therefore a particularly high level of performance and robustness of the AOCS (Attitude and Orbit Control System).

The objectives of the workshop are threefold:
* implement a realistic model of the satellite including actuator, sensor and estimator,
* design control laws to ensure a fine pointing during normal operation,
* validate the stability and the performance properties of the controlled system.
