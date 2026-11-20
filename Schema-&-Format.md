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

# Compression Format

**Overview**
--------
The compression format is designed to take plain text English and compact it in an efficient manner. Those is done through implied 
encoding on the morpheme level.

Note: It is English only for now as that is my only human language. We are already looking for help with localization if you're interested!

**Values Matrix**
----------
The values matrix is the crux of the compression. It holds decompressed morphemes, will also implying the compressed form of the morpheme without additional overhead. 

We will use A as our example.

{"Able","able", "Al","al", "As", "as","At", "at", "Ance", "ance", "And", "and", "Ante", "ante", "Anti", "anti"}

Every instance of the compiler will come with a set of hardcoded default morphemes in the values matrix. They exist within a range, and if
a given row does not have enough default entries to fill the range, it holds NULLs until the end of the default range. "A" shows a fully populated default range above. There is a row for each letter.

"Able", being the first morpheme, will bear the position of A0, and this is what it will be encoded to. "able" will encode as A1, "Al" as A2, and so forth. 

Users/agents are able to expand beyond the default range by appending into the user range. The user range begins the space after the end of the default range. The alphabetical ordering within the range resets, but the encoding does not. For example, if a user/agent wants to encode the entirety of the word "Apple", they can append it to the user range. If this is their first addition to the user range then, based on the example above, it will encode as A17. User encodings will not be shared from agent to agent; Apple could very well be A298 for another agent, but the default range will always be shared. 