This page seeks to setup some design goals for the project. As with everything they are up for discussion and will evolve over time. There is also assigned a "weight" to each goal. These are completely subjective but represent generally how important that goal is relative to the others, 10 being high - 1 being low.

Goal|Description|Weight
----|----|----
Framework Agnostic|Library should work with any current or future framework by limiting dependencies remaining generic|10
Module Agnostic|We are targeting the UMD module format to ensure our library can be consumed in the most ways possible|10
Single Entry|Desirable to import the library and be able to operate on the core object without instantiating an instance|10
es5 For dist|For the dist packages we are currently targeting es5 to ensure the widest support|8
Mindful of size|We want to ensure we are feature rich, while balancing the total size of the library|6
