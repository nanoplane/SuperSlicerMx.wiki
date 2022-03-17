Bubble Purge is required when any of the ports of a mixing nozzle are not used.  Configuration is one the Print Settings/Multiple Extruders page. and allows for specifying:
**Purging is enabled**: setting the flag activates.
**Bubble Purge separation**: number of layers between purges
**Bubble Purge Volume**: Volume of filament that is purged from the unused port.

Note: Bubble Purge activation is dependent on a filament mix ratio of 0 existing on any of the filaments on any of the used tools. ie: activation of bubble purge does not mean it will actually be used...

Bubble purge occurs at the beginning of each layer on the wipe tower.

When a tool mix ratio is set up for gradient or layer fill, bubble purge determination is based on overall port utilization over the height of the print.  This isn't exactly right, but is far less complex... maybe.

**Implementation thoughts**
Initialization:
- during mixing support initialization, keep track of whether any of the filaments have unused ports and set a property in config to generate_bubble_purges.

During make_wipe_tower need to allow for the space needed for the bubble purges. it's going to be mostly empty. add bubble purge region to the wipe_tower.

- during layer processing, if bubble purge required -> generate bubble_purge extrusions for each layer. this will contain the tool to use (the first one for that layer). modify wipe tower planner to include this as a separate region with the same tool and a flag that shows it's a bubble purge.

Wipe Tower is created in Print::_make_wipe_tower

During processing, modify to keep track of the volume of each Mixing filament used (2->6) if the tool is a mixing extruder.
if bubble purge required, and layer is a multiple of the bubble purge separation, Generate a mix ratio for the bubble purge based on which filament ports have not been used. use it to generate the purge Wipe Tower region... if not a multiple, then generate frame.

Some details:
- WipeTowerInfo - add purge flag for a tool change.  old_tool and new_tool will be the same as the first tool used in each layer....
WipeTower::tool_change - modify to handle purging tool change
Where does it handle open frame wipe....??
