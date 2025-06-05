Before starting with the EnglFeederExtension, read the [SlotSchultzFeeder page](https://github.com/openpnp/openpnp/wiki/SchultzFeeder-and-SlotSchultzFeeder) to understand the core concepts.

The EnglFeederExtension uses the same Hardware setup as the SchultzController. You will need a controller board that takes Gcode from OpenPnP to control the feeders.  The details for a low cost controller can be found [here](https://github.com/bilsef/SchultzController). 

## Extension Overview

This extension enhances the SchulzFeeder firmware by adding support for “wide” feeders—feeders with a tape width greater than 8 mm, whose internal status cannot be queried in the same way as the existing narrow feeders (≤ 8 mm), which support direct feedback and monitoring.

To accommodate these devices, a number of new **M-codes** (G-code commands) are introduced. When a wide-feeder-specific command is invoked, the firmware will:

1. Accept the command without producing a hard error  
2. Continue normal operation  
3. Disable certain safety and diagnostic features that would normally rely on feeder feedback  
4. Return a friendly status message indicating that the function is not supported or must be performed manually

## Limitations & Safety Notes

### Safety Features Disabled  
Since wide feeders cannot acknowledge errors or boundary conditions, features such as tape-end detection, stall detection, and error-count tracking are bypassed.

### Manual Verification Required  
Operators should confirm feeder status, pitch, and clear counts directly on the feeder’s own display or controls.

### Graceful Degradation  
Rather than causing the entire print job to halt, unsupported operations return an *ok* status with a descriptive message, so higher-level software can continue without interruption.


## Command Behavior Comparison: SchulzFeeder(Narrow Feeders)vs. EnglFeederExtension(Wide Feeders)

| **Actuator**           | **SchulzFeeder(Narrow Feeders) Behavior**                                                                                  | **EnglFeederExtension(Wide Feeders) Behavior**                                                                    | **Notes / Message Returned**                                                                                  |
|------------------------|--------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| **GetID**              | Reads the 16-bit feeder ID from EEPROM and returns e.g. `ID: 1234L` or `ID: 1234R`.                    | Always returns a generic placeholder.                                                       | `"ID: Wide feeder unknown ID"`                                                                                |
| **Pre-Pick**           | Opens the shutter; feeder must acknowledge with “ok Shutter opened” or error.                          | Attempts to open, but never errors—on failure still returns `ok`.                           | If feeder doesn’t ack: `"Pre-pick functionality is not available for specific wide feeder configurations."`   |
| **Post-Pick**          | Closes shutter **and** advances tape in one command (shutter closes + tape moves).                     | Behaves same as narrow feeder: close + advance, but any error during advance is ignored.    | On success: `"ok Tape advanced (error will be ignored)"`                                   |
| **GetCount**           | Reads the 24-byte EEPROM block and calculates the total feed count.                                    | Unsupported: no EEPROM read.                                                                | `"ok Feed count is not supported for wide feeders"`                                                           |
| **ClearCount**         | Writes zero to the feed-count bytes in EEPROM.                                                         | Unsupported.                                                                                | `"ok Feed count reset is not supported for wide feeders"`                                                     |
| **GetPitch**           | Reads pitch byte in EEPROM and returns e.g. `2 MM`.                               | Unsupported: instructs user to check local display/buttons.                                 | `"ok Check the status output on the wide feeder’s integrated display"`                                        |
| **TogglePitch**        | Reads EEPROM pitch, flips between 2 mm and 4 mm, writes back, and returns `ok Pitch set`.              | Unsupported: tells user to use the physical pitch-control buttons.                          | `"ok Adjust the pitch using the two control buttons located below the wide feeder’s display"`                 |
| **GetStatus**          | Queries feeder for status flags (e.g. shutter open/closed, tape end, errors). Returns e.g. `OK`/`ERR`. | Unsupported: always returns “unknown,” so host software knows it must be verified manually. | `"ok getFeederStatus: feeder UNKNOWN (verify feeder status manually)"`                                        |
| **DriverInfo**         | (M115) Reports firmware name and version.                                                              | Identical behavior—wide-feeder extension simply inherits host firmware info.                | `"FIRMWARE_NAME: Schultz Feeder Controller, FIRMWARE_VERSION: 2.0"`                                           |




## Narrow Feeder(≤ 8 mm) Actuators

The EnglFeederExtension is an extension of the SchultzFeeder(SlotSchultzFeeder ), and both use the same actuators. You will need to define the following set of actuators as described in the  [SchulzFeeder Wiki](https://github.com/openpnp/openpnp/wiki/SchultzFeeder-and-SlotSchultzFeeder) :
1. GetID   - Reads the feeder ID from the EEPROM.
2. Pre-Pick  - Opens the shutter.
3. Post-Pick  - Closes shutter and advances the tape.
4. AdvanceIgnoreError  - Normally the tape will not advance if the feeder reports an error.  This will ignore the error and advance anyway.
5. GetCount  - Reports current feed count.
6. ClearCount  - Resets the feed count to 0.
7. GetPitch  - Reports the current pitch setting.
8. TogglePitch  - Toggles between 2mm and 4mm pitch.
9. GetStatus  - Reports the feeder status.

If you are using more than one controller, you will need a set of actuators for each one.  They require unique names, so add a prefix or suffix to identify which controller they will be used with (for example East, West).

Example actuators in machine.xml

```
         <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzGetID" name="SchultzGetID" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
            <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
         </actuator>
         <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzPrePick" name="SchultzPrePick" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
            <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
         </actuator>
         <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzPostPick" name="SchultzPostPick" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
            <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
         </actuator>
         <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzAdvIgnorErr" name="SchultzAdvIgnoreErr" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
            <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
         </actuator>
         <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzGetCount" name="SchultzGetCount" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
            <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
         </actuator>
         <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzClearCount" name="SchultzClearCount" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
            <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
         </actuator>
         <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzGetPitch" name="SchultzGetPitch" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
            <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
         </actuator>
         <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzTogglePitch" name="SchultzTogglePitch" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
            <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
         </actuator>
         <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzGetStatus" name="SchultzGetStatus" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
            <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
         </actuator>
      </actuators>
```


## Wide Feeder(> 8 mm) Actuators

Please note that actuators for wide feeders must also be defined and then manually selected in OpenPNP for the wide feeders before use.

10. GetIDWide – Always returns a generic placeholder.  
11. Pre-PickWide – Attempts to open shutter; never reports an error.  
12. Post-PickWide – Closes shutter and advances tape; ignores any advance-error.  
13. AdvanceIgnoreErrorWide – Always advances, regardless of feeder errors.  
14. GetFeedCountWide – Unsupported — no EEPROM access.  
15. ClearFeedCountWide – Unsupported — cannot reset count remotely.  
16. GetPitchWide – Unsupported — must check the local display.  
17. TogglePitchWide – Unsupported — instructs user to use the physical controls.  
18. GetStatusWide – Always returns “unknown” — operator must verify manually.  



If you are using more than one controller, you will need a set of actuators for each one.  They require unique names, so add a prefix or suffix to identify which controller they will be used with (for example East, West).

Example actuators in machine.xml


```
<actuator class="org.openpnp.machine.reference.ReferenceActuator" id="ACT1839466fbd184e70" name="EnglGetID(WideFeeder)" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
<head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
</actuator>
<actuator class="org.openpnp.machine.reference.ReferenceActuator" id="ACT1839467ac30e9ef0" name="EnglPrePick(WideFeeder)" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
<head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
</actuator>
<actuator class="org.openpnp.machine.reference.ReferenceActuator" id="ACT1839474e9f8d70a8" name="EnglPostPick(WideFeeder)" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
<head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
</actuator>
<actuator class="org.openpnp.machine.reference.ReferenceActuator" id="ACT183947a1004b4d50" name="EnglGetFeedCount(WideFeeder)" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
<head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
</actuator>
<actuator class="org.openpnp.machine.reference.ReferenceActuator" id="ACT18394857210e1958" name="EnglClearFeedCount(WideFeeder)" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
<head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
</actuator>
<actuator class="org.openpnp.machine.reference.ReferenceActuator" id="ACT1839486167723654" name="EnglGetPitch(WideFeeder)" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
<head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
</actuator>
<actuator class="org.openpnp.machine.reference.ReferenceActuator" id="ACT18394872cf8e2d54" name="EnglTogglePitch(WideFeeder)" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
<head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
</actuator>
<actuator class="org.openpnp.machine.reference.ReferenceActuator" id="ACT1839488706a0f45c" name="EnglGetStatus(WideFeeder)" value-type="Double" value-type-confirmed="true" default-on-double="0.0" default-on-string="" default-off-double="0.0" default-off-string="" interlock-actuator="false" driver-id="DRV1685dcff7c76eec8" coordinated-before-actuate="false" coordinated-after-actuate="false" coordinated-before-read="false" enabled-actuation="LeaveAsIs" homed-actuation="LeaveAsIs" disabled-actuation="LeaveAsIs" index="0">
<head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
</actuator>
```


## Gcode Driver

Add a Gcode driver for each controller.  In the driver, you define the Gcode that is sent and the response regex for each actuator.  Here is a sample for the above actuators (Schulz and Engl - Controller).

```
        <driver class="org.openpnp.machine.reference.driver.GcodeDriver" id="DRV1685dcff7c76eec8" name="Feeder" motion-control-type="ToolpathFeedRate" communications="serial" connection-keep-alive="false" sync-initial-location="false" allow-unhomed-motion="false" units="Millimeters" max-feed-rate="1000" backlash-offset-x="-1.0" backlash-offset-y="-1.0" backlash-offset-z="0.0" backlash-offset-r="0.0" non-squareness-factor="0.0" backlash-feed-rate-factor="0.1" timeout-milliseconds="2000" connect-wait-time-milliseconds="2000" dollar-wait-time-milliseconds="50" visual-homing-enabled="true" backslash-escaped-characters-enabled="false" remove-comments="true" compress-gcode="false" compression-excludes="[]"" logging-gcode="false" supporting-pre-move="false" using-letter-variables="true" infinity-timeout-milliseconds="60000">
<serial line-ending-type="LF" port-name="COM6" baud="115200" flow-control="RtsCts" data-bits="Eight" stop-bits="One" parity="None" set-dtr="false" set-rts="false" name="SerialPortCommunications"/>
<tcp line-ending-type="LF" ip-address="127.0.0.1" port="23" name="TcpCommunications"/>
<simulated line-ending-type="LF"/>
<homing-fiducial-location units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
<detected-firmware>
<![CDATA[ FIRMWARE_NAME: Schultz Feeder Controller, FIRMWARE_VERSION: 2.0 ]]>
</detected-firmware>
<command type="COMMAND_CONFIRM_REGEX">
<text>
<![CDATA[ ^ok.* ]]>
</text>
</command>
<command type="COMMAND_ERROR_REGEX">
<text>
<![CDATA[ ^error.* ]]>
</text>
</command>
<command head-mountable-id="actSchultzGetID" type="ACTUATOR_READ_COMMAND">
<text>
<![CDATA[ M610N{IntegerValue} ]]>
</text>
</command>
<command head-mountable-id="actSchultzGetID" type="ACTUATOR_READ_REGEX">
<text>
<![CDATA[ ^ok.*ID: (?<Value>.+) ]]>
</text>
</command>
<command head-mountable-id="actSchultzPrePick" type="ACTUATE_DOUBLE_COMMAND">
<text>
<![CDATA[ M600N{IntegerValue} ]]>
</text>
</command>
<command head-mountable-id="actSchultzPostPick" type="ACTUATE_DOUBLE_COMMAND">
<text>
<![CDATA[ M601N{IntegerValue} ]]>
</text>
</command>
<command head-mountable-id="actSchultzAdvIgnorErr" type="ACTUATE_DOUBLE_COMMAND">
<text>
<![CDATA[ M601N{IntegerValue}X1 ]]>
</text>
</command>
<command head-mountable-id="actSchultzGetCount" type="ACTUATOR_READ_COMMAND">
<text>
<![CDATA[ M603N{IntegerValue} ]]>
</text>
</command>
<command head-mountable-id="actSchultzGetCount" type="ACTUATOR_READ_REGEX">
<text>
<![CDATA[ ^ok.*count: (?<Value>\d+).* ]]>
</text>
</command>
<command head-mountable-id="actSchultzClearCount" type="ACTUATE_DOUBLE_COMMAND">
<text>
<![CDATA[ M623N{IntegerValue} ]]>
</text>
</command>
<command head-mountable-id="actSchultzGetPitch" type="ACTUATOR_READ_COMMAND">
<text>
<![CDATA[ M608N{IntegerValue} ]]>
</text>
</command>
<command head-mountable-id="actSchultzGetPitch" type="ACTUATOR_READ_REGEX">
<text>
<![CDATA[ ^ok.(?<Value>.+) ]]>
</text>
</command>
<command head-mountable-id="actSchultzTogglePitch" type="ACTUATE_DOUBLE_COMMAND">
<text>
<![CDATA[ M628N{IntegerValue} ]]>
</text>
</command>
<command head-mountable-id="actSchultzGetStatus" type="ACTUATOR_READ_COMMAND">
<text>
<![CDATA[ M602N{IntegerValue} ]]>
</text>
</command>
<command head-mountable-id="actSchultzGetStatus" type="ACTUATOR_READ_REGEX">
<text>
<![CDATA[ ^ok.*Status: (?<Value>.+) ]]>
</text>
</command>
<command head-mountable-id="ACT1839466fbd184e70" type="ACTUATOR_READ_COMMAND">
<text>
<![CDATA[ M710N{IntegerValue} ]]>
</text>
</command>
<command head-mountable-id="ACT1839466fbd184e70" type="ACTUATOR_READ_REGEX">
<text>
<![CDATA[ ^ok.*ID: (?<Value>.+) ]]>
</text>
</command>
<command head-mountable-id="ACT1839467ac30e9ef0" type="ACTUATE_DOUBLE_COMMAND">
<text>
<![CDATA[ M700N{IntegerValue} ]]>
</text>
</command>
<command head-mountable-id="ACT1839474e9f8d70a8" type="ACTUATE_DOUBLE_COMMAND">
<text>
<![CDATA[ M701N{IntegerValue} ]]>
</text>
</command>
<command head-mountable-id="ACT183947a1004b4d50" type="ACTUATOR_READ_COMMAND">
<text>
<![CDATA[ M703N{IntegerValue} ]]>
</text>
</command>
<command head-mountable-id="ACT183947a1004b4d50" type="ACTUATOR_READ_REGEX">
<text>
<![CDATA[ ^ok\s+(?<Value>.+)$ ]]>
</text>
</command>
<command head-mountable-id="ACT1839486167723654" type="ACTUATOR_READ_COMMAND">
<text>
<![CDATA[ M708N{IntegerValue} ]]>
</text>
</command>
<command head-mountable-id="ACT1839486167723654" type="ACTUATOR_READ_REGEX">
<text>
<![CDATA[ ^ok\s+(?<Value>.+)$ ]]>
</text>
</command>
<command head-mountable-id="ACT18394872cf8e2d54" type="ACTUATE_DOUBLE_COMMAND">
<text>
<![CDATA[ M728N{IntegerValue} ]]>
</text>
</command>
<command head-mountable-id="ACT1839488706a0f45c" type="ACTUATOR_READ_COMMAND">
<text>
<![CDATA[ M702N{IntegerValue} ]]>
</text>
</command>
<command head-mountable-id="ACT1839488706a0f45c" type="ACTUATOR_READ_REGEX">
<text>
<![CDATA[ ^ok.*Status: (?<Value>.+) ]]>
</text>
</command>
<command head-mountable-id="ACT18394857210e1958" type="ACTUATE_DOUBLE_COMMAND">
<text>
<![CDATA[ M723N{IntegerValue} ]]>
</text>
</command>
</driver>

```

# Setup

![AddFeeder](https://user-images.githubusercontent.com/2394996/77239413-9d35bd80-6b97-11ea-9b1b-fa7b82e74a6a.png)
1. Add a SlotSchultzFeeder by using the New Feeder button in the Feeders panel. The feeder will have a default bank assigned. If you want to change the name, click New and overwrite the automatically assigned name.
2. Set the SlotSchultzFeeder's name by double clicking it in the table. Use whatever name you use to identify the slot on the machine.
3. Physically mount the feeder you wish to use in this slot.
4. Assign the Feeder Number from 0 to 40.
5. Select the actuators using the selection box for each actuator.
6. Test the acutators using the buttons to the right of the actuator name.
7. When the Get ID actuator is working, you should see the ID.  Click the New button next to the feeder line in the Slot panel.  A new feeder will be crated with the feeder ID.
8. For the feeder Location, use the fiducial dot of the feeder.  After assigning a Fiducial Part and adjusting the pipeline to recognize it, you can click the Fiducial icon to locate the feeder precicely.  This is also useful when swapping feeders in the slot, since the position can change slightly.
9. Choose the part that is installed in the feeder. Typically you will keep this value set until you replace the reel in the feeder.
10. Set the pick location of the feeder by centering the camera over the exposed part in the feeder and click the camera capture button in the Feeder Offsets section.  The offsets will be set to the feeder location minus the current location.  Adjust the rotation of the part in the feeder if required.
11. Click the Feed and Pick button in the toolbar and test it out!

![AddFeeder](https://github.com/user-attachments/assets/912ae4b4-fc9f-4eca-aca9-1f6814585090)


1. Add a EnglSchultzFeeder by using the New Feeder button in the Feeders panel. The feeder will have a default bank assigned. If you want to change the name, click New and overwrite the automatically assigned name.
2. Set the EnglFeeder's name by double clicking it in the table. Use whatever name you use to identify the slot on the machine.
3. Physically mount the feeder you wish to use in this slot.
4. Assign the Feeder Number from 0 to 40.
5. Select the actuators using the selection box for each actuator.
6. Test the acutators using the buttons to the right of the actuator name.
7. When the Get ID actuator is working, you should see the massage: ".  Click the New button next to the feeder line in the Slot panel.  A new feeder will be crated with the feeder ID.
8. For the feeder Location, use the fiducial dot of the feeder.  After assigning a Fiducial Part and adjusting the pipeline to recognize it, you can click the Fiducial icon to locate the feeder precicely.  This is also useful when swapping feeders in the slot, since the position can change slightly.
9. Choose the part that is installed in the feeder. Typically you will keep this value set until you replace the reel in the feeder.
10. Set the pick location of the feeder by centering the camera over the exposed part in the feeder and click the camera capture button in the Feeder Offsets section.  The offsets will be set to the feeder location minus the current location.  Adjust the rotation of the part in the feeder if required.
11. Click the Feed and Pick button in the toolbar and test it out!

There are some options for the PrePick and PostPick actuators, depending on how you will use the feeder.  

# Usage

Once a slot is configured you should not have to change it's location, bank or actuators. In daily use, all you will need to do is change the feeder that is installed in the slot.

## Moving a Feeder to a New Slot

1. Select the slot in the Feeders tab.
2. In the configuration panel below, click the Feeder dropdown and select the new feeder to install in the slot. If the feeder was previously installed in another slot it will be removed from that slot and installed in the selected one.
3. Press Apply to save your changes.

## Changing a Part or Reel

To change the part installed in a particular feeder:

1. Select the slot in the Feeders tab that holds the feeder you want to change.
2. In the configuration panel below, click the Part dropdown and select the new part for this feeder.
3. Press Apply to save your changes.
4. If you would like to keep track of how many parts are used, you can clear the count.



