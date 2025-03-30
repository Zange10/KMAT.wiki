# Intro
This Tutorial will guide players who may be new to the concept of multi swing-by transfers using a transfer from Kerbin to Eeloo inside KSP's stock system. We will:
- Determine a suitable trajectory
- Fly this trajectory inside KSP

As we will be playing inside the stock system with Kerbal Time, make sure to go to the settings tab inside the tool after startup and select 'Kerbal Time' as datetime type.

# Determine a suitable trajectory
## Determine suitable itineraries
On the Itinerary Calculator tab, set the celestial system and the bodies as desired (the 'Stock System' as the system and 'Kerbin' and 'Eeloo' as departure and target body respectively). We will be looking for a transfer starting within the first year, therefore we limit the departure date accordingly. To get a sense of how long we will fly and how much $\Delta$ v will be required, we can look at the duration and costs of a Hohmann transfer from Kerbin to Eeloo:

- Duration: 1586 days
- Departure $\Delta$ v: 2091 m/s (from LKO)
- Arrival $\Delta$ v: 1409 m/s (incl. Circularization)

Having this info, we get a rough sense about what values we should choose for duration and $\Delta$ v-costs. Because we need to account for the additional swing-bys, we may choose a value of 3000 days. For the departure $\Delta$ v-costs we choose a value that is smaller than the Hohmann one (but high enough to get to e.g. Eve comfortably), because otherwise we could just use a direct transfer. 1500 m/s seems like a good fit. At this point we will not concern ourselves with the arrival $\Delta$ v (you may choose to do this if you want).

To let the analysis run a little bit faster, we can also limit the bodies of our transfer. We may choose to ignore trajectories which include Moho or Dres, because the energy they would give us would most probably not be relevant enough.

Having set the parameters, we can run the analysis. This should take under a minute as we set relatively thight constraints (other analyses might run considerably longer). After the analysis is finished, store the results in a file.

<img width="573" alt="ic_calc" src="https://github.com/user-attachments/assets/05f4b49a-e69b-487c-816f-2df65b7ffe88" />

## Choose the best itinerary
We can now load the results into the Porkchop Analyzer. Here you can see all the transfers that were determined inside the plot departure date against travel duration. The $\Delta$ v-costs are visualized as colors (cyan = good, pink = bad) with the best one having a slightly bigger red dot. This trajectory is shown below and will be stored if you press the 'Save best Itinerary'-button.

Because we want to reach Eeloo and get into orbit around it, choose 'Circularize' as the 'Last Transfer'. You may go through each step of the best itinerary (using the arrows) or play a bit around with the filters. In the end we save the best itinerary.

<img width="572" alt="pa_page" src="https://github.com/user-attachments/assets/ef7c48ce-7c3f-404c-9c6d-4a1688c39fca" />

## Getting trajectory parameters
We can now load the transfer into the transfer planner. We will use the transfer planner to get some useful information regarding the itinerary, including the departure, fly-by and arrival dates, the $\Delta$ v-costs and the fly-by periapsides ('AltPer'):
1. Kerbin (01-001): departure $\Delta$ v around 1300 m/s
2. Eve (01-182): fly-by periapsis of around 150 km
3. Kerbin (03-196): fly-by periapsis of around 300 km
4. Jool (05-424): fly-by periapsis of around 230 000 km
5. Eeloo (07-220): circularization $\Delta$ v around 1420 m/s

(You can see the respective parameters of each step by going through the steps using the arrow-buttons.)

# Using the trajectory in KSP
## Parking orbit
This tool will not help to get into orbit, but assumes, you start from (the perfect) parking orbit. To get there, you may choose to use the transfer window planner fork as a helping hand. Set the arrival body to Eve (first fly-by) and constrain the departure date as well as the travel duration. If you don't have a tool to get into a specified parking orbit, you may launch into a less optimal parking orbit. This will require you to make an inclination change during ejection and will cost some $\Delta$ v.

<img width="846" alt="parking_orbit_twp" src="https://github.com/user-attachments/assets/a72addef-66ff-4d1a-9327-074e9660903d" />

## Initial transfer
We set up a maneuver node and try to hit Eve at around 01-182 (doesn't need to be perfect). The closer we are now, the smaller the correction burn. The maneuver node should cost around 1300 m/s (with no inclination change).

<img width="312" alt="hitting_eve" src="https://github.com/user-attachments/assets/82419993-6af6-406b-b600-7efa962f60da" />



## Multi swing-by itinerary
### Targeting Kerbin
We execute the maneuver and create another maneuver node a few days after leaving Kerbin SOI. From here we will target Kerbin behind the Eve fly-by by first aiming at a fly-by periapsis of around 150 km.

<img width="544" alt="eve_fb" src="https://github.com/user-attachments/assets/3425856a-3885-45fe-8919-efb8a88d3155" />

We will know which side of the planet is the right one depending on the shape of the resulting orbit around the sun. Try matching the orbit to the one in the Transfer Planner.

<img width="659" alt="tf_orbit2" src="https://github.com/user-attachments/assets/7f453c3b-3aa0-4504-ae2c-a7d43b8a4723" />
<img width="320" alt="tf_orbit2_plan" src="https://github.com/user-attachments/assets/53c2fed6-953f-434f-91e6-2a3ca296effa" />

Now we can try hitting Kerbin at around 03-196 using our maneuver (the closer we are now, the cheaper it will get later). Use small steps of Prograde/Retrograde and Normal/Antinormal. If the trajectory changes to drastically to be controlled, create a maneuver node at a later time. This will make things easier but also a bit more costly (this cost may be negligible).

<img width="325" alt="kerbin_fb" src="https://github.com/user-attachments/assets/5ee4829a-0cb5-44bd-b20c-887b393fe9c8" />

From now on, the thrust limiter is our best friend for the execution of the maneuvers.

### Targeting Jool
After executing the maneuver (or maneuvers) and swinging by Eve, we create another maneuver node before we swing by Kerbin. Here we target (as before with Eve) a fly-by periapsis of 300 km, target the shape of the orbit around the sun and target a Jool fly-by at around 05-424.

<img width="582" alt="tf_orbit3" src="https://github.com/user-attachments/assets/64f9eb4d-1ba7-4ace-ae20-448491a8ed12" />\
<img width="534" alt="kerbin_fb_peri" src="https://github.com/user-attachments/assets/a23a5014-b4d4-4ae7-80cf-c44597da7061" />\
<img width="294" alt="jool_fb" src="https://github.com/user-attachments/assets/72756d91-3244-4199-a6cd-78ebe358aa8f" />

### Targeting Eeloo
After we execute the maneuver and swing by Kerbin, we do another maneuver on the way to Jool with which we target fly-by periapsis of 230 000 km, target the shape of the orbit around the sun compared to the one given by the Transfer Planner and target an Eeloo fly-by at around 07-220. Here we can also target a closer fly-by date to the target date at Jool, if our current date deviates more than we want.

<img width="632" alt="tf_orbit4" src="https://github.com/user-attachments/assets/34f74655-ff46-4e1d-9aef-4ac8ffd66204" />\
<img width="625" alt="jool_fb_peri" src="https://github.com/user-attachments/assets/dc9e01ad-8d32-4b40-bc32-bc08b54822ec" />

## Arrival

After our fly-by of Jool and before we get to Eeloo, we adjust our orbit so that we can reach our final orbit around Eeloo (e.g. low periapsis, your basic interplanetary approach). And we arrive at Eeloo...

<img width="469" alt="arrival_at_eeloo" src="https://github.com/user-attachments/assets/333348ac-5c07-4d65-a7a7-88049a80a540" />

# Comparison of transfer to Hohmann
When I followed this transfer, I had the following $\Delta$ v-costs:
1. Departure: 1298 m/s
2. Correction prior to Eve swing-by: 16 m/s
3. Correction prior to Kerbin swing-by: 3 m/s
4. Correction prior to Jool swing-by: 9 m/s
5. Correction prior to Eeloo arrival: 0 m/s
6. Arrival: 1395 m/s

--> Total: 1298 m/s + 28 m/s + 1395 m/s = 2721 m/s

If we compare that to the Hohmann transfer values (2091 m/s + 1409 m/s = 3500 m/s), we can see that we gain a lot of efficiency during departure.

Also: The better you are at targeting fly-bys, the less expensive become the correction maneuvers.