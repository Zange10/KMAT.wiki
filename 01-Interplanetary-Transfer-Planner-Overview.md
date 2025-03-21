# Tool Description
The interplanetary transfer planner is a tool to give you an overview of transfer windows from a starting planet to a destination planet. In this case, transfer windows do not only include direct transfers from planet A to planet B, but also include transfers using swing-by at other planets as well.

The aim of this tool is to be accessible for people who don't have a lot of experience (if any) with interplanetary transfers using swing-bys. The only aspects of your transfer you really need to know are:
* The celestial system of your transfer (e.g. solar system or Kerbol system)
* Your starting and destination planet
* The time frame in which you want to launch
* The latest arrival date or the longest travel duration you desire
* Optionally (but recommended) $\Delta$ v-requirements for the transfer

If you are looking for a helping hand with the planning of efficient interplanetary transfers or you want to get started with interplanetary gravity assists, this might be the tool you are looking for.

## Itinerary Calculator
When you first start the program you will be looking at the view of the Itinerary Calculator (see image below). From this view you will set the parameters for and initiate the analysis:
1. The celestial system of your transfer. Available systems are loaded on program startup. (More on the handling of celestial systems in the [Celestial System section](https://github.com/Zange10/ksp-ro-tools/wiki/01-Interplanetary-Transfer-Planner-Overview#celestial-system) below.)
2. The body from which you plan on departing and the body you want to arrive at.
3. The time frame and transfer duration limits. These need to be in a specific format (YYYY-MM-DD for Real Solar System time and YYY-DDD for Kerbal time). (More on handling of time and dates in the [Time section](https://github.com/Zange10/ksp-ro-tools/wiki/01-Interplanetary-Transfer-Planner-Overview#time).)
4. The $\Delta$ v-constraints. The departure $\Delta$ v is the required change in speed you need at departure (duh!) and satellite $\Delta$ v is all the remaining $\Delta$ v-costs. The total is the sum of the departure and satellite $\Delta$ v. It is optional to set them to a lower value, but highly recommended to decrease calculation time and size of the results file. The final transfer type decides whether you have a fly-by at your destination, a capture burn or a circularization burn. The required satellite $\Delta$ v is directly dependent on that selection. (The capture or circularization burn as well as the departure burn are currently set at 100km above the body's atmosphere or, if no atmosphere exists, the body's surface).

![image](https://github.com/user-attachments/assets/b88c4c13-4651-4f48-8bf5-795931b0aab7)

The time the calculation takes is dependent on how constraint the parameters are set. Meaning the more you know what you are looking for, the faster the analysis. You can expect runtimes between under a minute to up to a few hours. The analysis takes longer if it finds more transfer opportunities (this also applies to single departure dates).

When the analysis is finished and if it found any transfers, you will then have the option to save the results in a .itins-file. This file is needed for the next step. If you do not save the results, they will be lost. (This is a binary file with its own format.)

(The analysis will btw use every CPU-Juice from every core it can get. This is expected.)

## Porkchop Analyzer
In the porkchop analyzer (you probably won't analyze actual porkchop plots but I am bad at naming stuff) you will analyze the results from the Itinerary Calculator. For that, you load the .itins-file and the analyzer will visualize the determined transfers by putting them on a plot transfer duration against departure date with the required $\Delta$ v-costs being visualized as colors (cyan = good, pink = bad).

The shown transfers can be limited by the given filters next to the plot (if the filters don't match the plot, update the filter). If you switch to the group selection, you can also see and/or limit the possible transfer sequences. (At this time you need to try and match the numbers with the bodies. I haven't found a clean solution for this yet. 1 could be Moho/Mercury, 3 could be Kerbin/Earth, etc.)

The most efficient transfer gets a red dot on the plot and is visualized below the plot. You can shift through the transfer steps and get some limited information on the departure/fly-by/arrival.

The best found transfer can be stored in a .itin-file (again a binary file with a custom format) to use in the next step.

## Transfer Planner



# Good to know
## Time
The time format can be set in the settings tab. There are currently three formats to choose from:
1. ISO time (ISO8601; Format: YYYY-MM-DD; 1 year = 365 days (365.25 days); 1 day = 24 hours) \
Use this one only for the real solar system
2. Kerbal time (Format: YYY-DDD; 1 year = 426 days; 1 day = 6 hours)
3. ISO-like Kerbal time (Format: YYY-DDD; 1 year = 365 days; 1 day = 24 hours)

## Celestial System
The celestial systems are stored in the respective subfolder. The program will load every system it can find in there at startup. At the moment you can only import your own celestial by creating a .cfg file for it. The format is important and should be followed:
```
[NAME OF THE SYSTEM]
system_property = x

[NAME OF CENTRAL BODY]
body_property = x

[NAME OF CHILD BODY1]
body_property = x

[NAME OF CHILD BODY2]
body_property = x

...
```
You can look at other system .cfg-files to see which properties are available. Not all properties are required but some are strictly needed for the system to be able to be loaded and for the calculator to create some usable results:
* For the celestial system:
  * _number_of_bodies_ (the number of bodies in the system excluding the central body)
  * _central_body_ (name of central body - this needs to be the same name as the first body)
* For the bodies:
  * _gravitational_parameter_
  * _radius_
  * The six orbital elements: _semi_major_axis_, _eccentricity_, _inclination_, _raan_, _argument_of_periapsis_ and _true_anomaly_ut0_ (ut0 = t0)

The id is only needed when the _propagation_method_ is set to '_EPHEMERIDES_'. In this case the ephemerides of the planets and celestial bodies of this system are retrieved from [JPL's Horizon API](https://ssd.jpl.nasa.gov/horizons/app.html#/) using their respective IDs. This obviously only works for the real solar system!

## Limitations
* The calculator only uses 2-body physics - It works quite well, because the solar system is in 99% of the time a 2-body system, but the results should not be taken as a guarantee. The swing-bys are assumed to affect the spacecraft instantaneously in a single point.
* No deep space maneuvers - Deep space maneuvers introduce at least two more degrees of freedoms to the analysis, making transfers which use the extremely time consuming to determine.
* No resonance orbits - A transfer orbit from one planet to the next will never rotate above 360° of its true anomaly (waiting orbit). This might come in the future as it is relevant for transfers to Mercury or Moho.

# Why this tool was created
After playing RP-1 for quite some time I wanted to step up my game regarding interplanetary transfers and recreate my own Voyager- or Cassini-Huygens-like transfers. Or more precisely, I wanted to try my luck with interplanetary transfers using swing-bys and gravity assists to get more efficient transfers. But the available tools I found were either useless (less efficient than direct transfers) and/or required me to guess a specific sequence of swing-bys. As the state of the solar system changes constantly, no transfer is like the other and a general perfect sequence does not exist.

Because just winging it and hoping for the best after launch is in most cases less efficient (and also not really realistic), I wanted to determine all my options for interplanetary transfers. For that purpose I started working on this calculator for finding transfer possibilities, using only my knowledge from years of playing KSP and using the knowledge I gained in Uni.