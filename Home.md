Welcome to the lettuce wiki! You can find topics in the sidebar on the right.


## Quick navigation

| Overview            | Getting started             | Downloads          | Technical Documentation              |
|---------------------|---------------------------------|--------------------|--------------------------------------|
| [[assets/lightbulb-o_969696_64.png]] | [[assets/fighter-jet_969696_64.png]] | [[assets/cloud-download_969696_64.png]] | [[assets/book_969696_64.png]] |
| [[About lettuce|About lettuce]] | [[Getting started|Getting-Started]]     | [[Download|Download]] | [[Technical Documentation|Technical Documentation]]|
| Introducing lettuce - why it's built and what it does | How to contribute | A step-by-step guide to use lettuce | Detailed technical documentation on lettuce |


## 3.x and 4.x branching policy

lettuce is available in two major versions. The 3.x stream and the 4.x stream. Both streams are maintained. The 4.x stream introduced breaking changes, as a user of 3.x you might be interested in the [[Migration guide from 3.x to 4.x|Migration-from-3.x-to-4.x]]. 

Following rules should give a guidance for the stream in which a particular change is done:

**Changes affecting both streams**
* New Redis commands (such as `HSTRLEN`)
* Bugfixes

**Changes for the 4.x stream only**test
* New Redis paradigms
* Enriching the API (such as multi-key command execution in the Cluster API)
* Technical improvements to the client (such as the [[Reactive API|Reactive API (4.0)]])

The 3.x stream will be maintained at least until end of 2016.