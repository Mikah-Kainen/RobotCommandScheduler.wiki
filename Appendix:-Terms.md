## Terms

The Robot Command Scheduler uses many terms. In case you are reading and forget what a term is, I have gathered all of them here for your reference and convenience!

- RCS: Robot Command Scheduler
- Scheduleable: A command that is ready to be scheduled by the RCS. The Scheduleable includes core behavior, initialization and cleanup functions, the resources used by the command, scheduling flags, and other scheduling metadata.
- Group: Groups are the core of the RCS, and provide the schedule structure for Scheduleables(e.g. whether to run Scheduleables in parallel or sequentially). At their core, groups are made of a list of Scheduleables, but are also Scheduleables themselves. This means that groups can be scheduled within other groups.
- Scheduler: There is a special group called Scheduler, where all other Groups and Scheduleables are expected to be Scheduled. This is not a hard rule but rather for the convenience of the programmer. When running Scheduler, special memory cleanup policies have been implemented with the expectation that Scheduler will only complete once, and that there are no other copies of Scheduler.