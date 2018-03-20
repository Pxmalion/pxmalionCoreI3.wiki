# PxmalionCoreI3 lcd2004 menu tree

```shell 
|
├───Main 
├───Info screen
├───Prepare
|    ├───Main               # return 
|    ├───Auto home          # auto back home 
|    ├───Auto leveling      # auto bed leveling 
|    ├───Change filament    # loading filament and unloading filament automatically
|    |    ├───Main          # Back To Previous Menu 
|    |    ├───Load filament     
|    |    └───Unload filament
|    ├───Adjust Z-axi       # up and down Z-axi three times.
|    ├───Move axis          # move x/y/z axis and filement Manually (Use the controller wheel (or arrow buttons) to adjust the axis position).  
|    |    ├───Prepare
|    |    ├───Move X
|    |    ├───Move Y
|    |    ├───Move Z
|    |    └───Extruder
|    ├───Fil RunOut Disable/Enable     # Fil RunOut Disable - when u see Disable,it mean this time filament runout is activate, click this it will disable filament runout sensor.
|    ├───Leveling Conf Active/disable  # Active mean's no bedleveling parameter compensation will be use. Clicking it will change to disable,means bedleveling parameter compensation will be use.
|    ├───Disable steppers       # Disable steppers, that you can move turning stepper by hand.
|    ├───Cooldown           #  stop heating(shown if currently heating).
|    ├───Preheat PLA        #  preheat nozzle or bed temperature 
|    |    ├───Prepare   
|    |    ├───Preheat PLA       # preheat Nozzle  
|    └───Advanced Features      # (familiar with printer is need,so you realize what u are doing )
|         ├───Main
|         ├───Set home offsets      # Set the home offset based on the current_position
|         └───Unified Bed Leveling  # leveling and mesh editing(It's very large and complex,reference http://marlinfw.org/docs/features/lcd_menu.html#unified-bed-leveling)  
├───Control
|    ├───Main
|    ├───Temperature    # set the target temperature for nozzles and the bed, fan speed, AUTOTEMP, PID factors, and material preheat settings. (reference http://marlinfw.org/docs/features/lcd_menu.html#temperature)
|    ├───Store settings     # store current bed leveling parameter.
|    ├───Load settings      # load prestore setting from system.
|    ├───Restore failsafe   # Factory rest
|    ├───Initialize EEPROM  # Factory rest,and init your system memory.
|    └───Advanced Features  
|         ├───Main 
|         ├───MOtion        # reference to http://marlinfw.org/docs/features/lcd_menu.html#motion .
|         |    ├───Control
|         |    ├───Z offset     # MESH_BED_LEVELING && LCD_BED_LEVELING
|         |    ├───Velocity     
|         |    ├───Jerk
|         |    └───Steps/mm
|         └───Filament      # reference to http://marlinfw.org/docs/features/lcd_menu.html#filament .
└───About Printer
         ├───Fil RunOut Disable  # disable filement runout sensor
         ├───Sensor Info         # check all the sensor to Confirm it work normally. 
         ├───Printer Info        # produce time and firmware version. 
         └───Printer Stats       # how long you printer have been printing.
         
```