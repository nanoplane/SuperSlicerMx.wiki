Bubble Purge is required when any of the ports of a mixing nozzle are not used.  Configuration is one the Print Settings/Multiple Extruders page. and allows for specifying:
**Purging is enabled**: setting the flag activates.
**Bubble Purge separation**: number of layers between purges
**Bubble Purge Volume**: Volume of filament that is purged from the unused port.

Note: Bubble Purge activation is dependent on a filament mix ratio of 0 existing on any of the filaments on any of the used tools. ie: activation of bubble purge does not mean it will actually be used...

Bubble purge occurs at the beginning of each layer on the wipe tower.

When a tool mix ratio is set up for gradient or layer fill, bubble purge determination is based on overall port utilization over the height of the print.  This isn't exactly right, but is far less complex... maybe.

**Implementation thoughts**

Wipe Tower is created in Print::_make_wipe_tower
One option is to integrate Bubble purge into the normal Wipe Tower. The other option is to build a separate tower for Bubble Purge (attached to the beginning of the main tower)..
This requires some significant changes to support the bubble purge:
- want to insert the bubble purge (or an empty frame) at the beginning of each layer.
- maybe treat the bubble purge as an extra (virtual) tool?? that takes over the first tool in the layer for the bubble purge and then restores the original mix ratio and continues??  
- maybe treat bubble purge tower as a completely separate entity.