# Event

Events are representations of humans meeting at a common location for some purpose that recur.
These events are used to represent the duplicatable structure of a group's event.

## Attributes
* type - ( like category )
* date-time
* duration
* location
* description
* contact

# Event Instance

An event instance is created when the previous instance has passed. It's used the represent an actual event.
Contains many duplicate fields imprinted from the related event so they are changeable per instance.

* event
* location
* agenda
* canceled

# Types

Types are related to events and help users differentiate the different types
* Meeting
* HackNight
* Co-working
* Conference


# Content Categories

describe the type of content the user may expect at an event.

# Locations

Hold information about common event locations

* name
* address
* lat/lng
* parking details ( what are good places to park )
* entry info ( how to get to the event ) 