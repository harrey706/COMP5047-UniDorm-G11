Class Design
this design is based on the warden Subsystem inspection in which allows the wardens to complete and save information when there is no internet connection.
Classes:
Warden - stores the wardens details
Building - stores building informations
Inspection - stores inspection details 
Checklist - holds the inspection checklists
Items - stores he questions and results of the individual inspection 
Photo - stores photos taken during the inspections
Manager - saves pending inspection in which will be synchronised if connection is stable 

Relationships
Wardens are able to complete various inspections at once as each inspection belong to a building.

Design decisions
All of the classes are separated in a way that each one of the classes has a clear responsibility. by doing so the system will be much easier to comprehend and to maintain.
and also Manager will be used if data is not available at the time.

Epilogue
overall, the design supports offline inspection by allowing the wardens to save their information such as texts and checklists before synchronising them when connection is available 
