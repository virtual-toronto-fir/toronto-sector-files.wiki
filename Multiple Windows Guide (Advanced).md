# Multiple Windows

This is an advanced guide describing how to use both profiles simultaneously using the EuroScope proxy function. It is NOT mandatory for normal controlling.

1. Launch the primary profile (`CZYZ.prf`).
>[!IMPORTANT]
> The Primary profile must always be launched first.
2. WAIT for EuroScope to fully load.
3. When and only when the primary window has fully loaded, launch the other profile (`CZYZ-Easy.prf`).
4. You may split the two windows half-and-half on your screen. To do this, right-click the Maximize icon in each window and select `Left half` or `Right half`, as appropriate.
   <br> <p align="center"> <img src="figures/screenpos.png" width="150"> </p>
5. Only one window is allowed to connect to VATSIM. The other window(s) 'proxy' everything through the main window.<br> You must ensure the Proxy Server is running in the main window. In the main window, press `CONNECT`, look in the `Proxy Connection` section in the top right and ensure you see `Proxy listener is running` in the status.
   <br> <p align="center"> <img src="figures/proxy-listener.png" width="800"> </p>
6. If the proxy listener is running, skip to the next step.<br>If not, try to start it by pressing `Start Proxy Server` (normally EuroScope automatically starts it for the first window). If this fails, it means another EuroScope window is already running a proxy listener. Check the status of the proxy listener in each window and STOP all other listeners, then try again. If it still fails, you must stop any programs on your computer that use port `6410`.
7. `Close` the Connect dialog in your main window.
8. Open the `Connect` dialog in the SECONDARY window (the Easy profile). Fill all of the following fields:
  - Selection Connection Mode: To VATSIM via proxy
  - Callsign, Real Name, Certificate
  <br> <p align="center"> <img src="figures/proxy-connect.png" width="800"> </p>
9. Press `Connect`.<br>This does not connect you to VATSIM, it just links your EuroScope windows together. If done correctly, you should see a proxy icon replace the `CONNECT` button at the top of EuroScope, as shown below. If you see a message about setting a logoff time, cancel — you did not set the connection mode.
<br> <p align="center"> <img src="figures/proxy-icon.png" width="150"> </p>
10. Your EuroScope windows are now connected, and you are ready to connect to the network. In the future, provided the windows are opened in the correct order, and the first window fully starts before launching others, all other EuroScope windows should automatically connect to the proxy server, indicated by the icon shown above. Repeating steps 5 to 9 is only necessary if the proxy connection fails.
