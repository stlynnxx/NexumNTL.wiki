# Organizational Schema

NexumNTL uses an uncomplicated schema: 

{'MemoryKey':{'association',@associator }};

**Live Example**
------
{'Glovebox': {'Registration', 'Napkins', 'Ketchup Packets'}};\
{'Interior': {'Seat', 'Steering Wheel', 'Cupholder', @Glovebox}};\
{'Car':{'Door', 'Engine', @Interior}};\

**Memory Key**
--------
A memory key serves as an identifier for a given row of metadata, as shown above. In the live example, "Glovebox", 
"Interior" and "Car" are all memory keys. 

**Association Bank**
--------
The data held within the braces following the memory key. In the live example, "{'Door', 'Engine', @Interior}",
"{'Seat', 'Steering Wheel', 'Cupholder', @Glovebox}", and "{'Registration', 'Napkins', 'Ketchup Packets'}" are association banks. 

**Association**
-----
An association is any given piece of metadata tied to a given memory key. In the live example, "Door", "Engine", 
"Seat", "Steering Wheel", "Cupholder", "Registration", "Napkins", and "Ketchup Packets" are all associations. 

**Associator**
-------
An associator is a memory key being used as an association for another memory key. Associators are preceded by the @ prefix within the association bank. Whenever an associator is used, all of it's associations are also embedded into the parent memory key, until the end of the given "branch".

**Branch**
------
The entire path from memorykey -> associator-> all embedded associators and associations. 
In the live example, the branch goes from "Car", to "Interior", and then "Glovebox". The entire branch is
those memory keys and their associations/associators.

