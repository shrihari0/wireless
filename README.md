# CPU FAN CONTROL 
This is my First Repo
<br>
Access me 

1. Check Current Power Plan
Command: powercfg /getactivescheme If it shows Balanced, your system is already in safe mode.

3. Check CPU Maximum State
Command: powercfg /query SCHEME_CURRENT SUB_PROCESSOR PROCTHROTTLEMAX
100% = full power (fan loud) 85–90% = recommended (cooler & quieter)
   
5. Reduce CPU Load (Recommended)
Commands: powercfg /setacvalueindex SCHEME_CURRENT SUB_PROCESSOR
PROCTHROTTLEMAX 85 powercfg /setdcvalueindex SCHEME_CURRENT SUB_PROCESSOR
PROCTHROTTLEMAX 85 powercfg /setactive SCHEME_CURRENT This safely lowers
temperature and fan noise.

7. Restore Full Performance
Commands: powercfg /setacvalueindex SCHEME_CURRENT SUB_PROCESSOR
PROCTHROTTLEMAX 100 powercfg /setdcvalueindex SCHEME_CURRENT SUB_PROCESSOR
PROCTHROTTLEMAX 100 powercfg /setactive SCHEME_CURRENT

Safety Notes
- These settings do NOT damage your CPU - Loud fans mean the cooling system is working - Keep
vents clean and laptop on a hard surface
