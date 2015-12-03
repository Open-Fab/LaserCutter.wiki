# Firmware

The firmware used is: https://github.com/TurnkeyTyranny/laser-gcode-exporter-inkscape-plugin

The version currently on the laser cutter has a bug where z-homing causes an endless hang. The easiest way to get around this is to not home the z axis. If you do powering off and disconnecting from computer is the only way to fix that. Newer versions have apparently fixed this issue.

# G-code generation

The g-code generator used is: https://github.com/TurnkeyTyranny/laser-gcode-exporter-inkscape-plugin/commits/master

This uses inkscape. For precise work you can use a cad program, such as libre cad, and import the file into inkscape.

Please use the latest version only, there was a bug in all previous versions where at the start of every cut the z axis would be homed which caused a crash.