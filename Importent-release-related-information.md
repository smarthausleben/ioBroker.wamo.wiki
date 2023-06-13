# Release 

## 0.3.0 (Jam Protection release)

Since the Jam Protection release (Version 0.3.0) a scheduled move of the main valve was added and can be activated and scheduled in the adapter settings area (Tab: Tasks)

Be verry careful with this functionality because it will close and open the main valve in order to prevent it to get stuck in open position and therefore will not close in case of an leakage.

The Jam Protection can be planed using a CRON schedule which will also be configured in the adapter settings Tasks tab. Be verry careful there as well, because if you schedule a jam protection for example every 1 Minute you are having big trouble because your main valve will close and open every minute!

During the Jam Protection activity, no regular states (Valve, Alarms etc.) will be updated in order to prevent false trigger you may have set on of those states.

If the main valve is already in closed position, the Jam Protection activity will not be performed in order to prevent opening the main valve. If there is water consumption at start of Jam Protection the action will be delayed for 1 minute. After 10 faild attempts (water still flowing) Jam Protection will be aborted.

`If during the Jam Protection activity communication to the device gets lost or the WAMO adapter or ioBroker itself crashes or will be stopped, the main valve will stay in the last commanded position! This means if something gets wrong, the valve could be closed and needs to be opened by yourself using the related app or the button on the device itself.`

## 0.4.0 `upcomming` (SafeFloor Connect release)

`The data read functionality is not yet really useful implemented into the SafeFloor Connect. Currently the Floor Sensors are going immediately into sleep mode after they woke up and have send their information’s to the SYR cloud. Therefore there is no way to catch the device during this period yet. So in order to read out Floor Sensors with this ioBroker adapter you have to activate the Option “Keep online” in the adapter settings tab “SAFEFLOOR UNITS” and wake up the device by pushing the button inside the unit. But this means that the device is not going into sleep mode anymore and therefore the device battery’s will be drained really quick. At the moment the only viable solution is the use of an battery adapter.`
