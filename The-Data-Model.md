The model for the Social Inclusion App is based on the concept of an Activity.  The purpose of the app is to get participants to support building their social skills.  The data model is build to provide participants the instructions to complete the activities, track the time spent and gather feedback on their reaction when performing the activities.

The Activity Class contains

* name: A string that is used to display on the title of each view controller
* activityCode: This string is used the logging completed activities
* description: A string used to hold an overview of the activity
* icon: This is a pointer to a image file to be used to display in the Activities Collection View Controller where * participant can choose and activity
* category: This is a property that is yet to be implemented
* instructions: This is an array of the type Instructions that can have a variable number of instructions for a particular activity

The Instructions Struct contains

* title: This is the title of the instruction that is displayed at the top of the instructions view controller
* instructionCode: This is a string we use to track time spent on each instruction
* details: This is the detailed text for a specific instruction
* image: This is an optional property that could be used to add an image to the instruction 
* socialSkill: This is an optional property that identifies a social skill with a particular step. Not implemented but planned to be used for a future enhancement
* socialSkillText: This is optional text to be displayed if an instruction as an associated social skill.

The ActivityLogItem Class contains

* dateCompleted: This is of Date type and is updated with the activity completes
* reaction: This is an enum of emoji's for the participant to choose based on their mood at the end of an activity
* recording: This is currently implemented as a string type to capture typed text, plans to change or add to this property to capture a brief voice recording
* participantCode: When a participant launches the app they are prompted to login with a participant code this is added to the ActivityLog for submission to the web service
* activityCode: This identifies a particular activity when completed activities are added to the log
* instructionTimer: This is an array of Instruction Timers that is used to record the stop and start time of each step of the activities instructions

The InstructionTimer Struct contains

* instructionCode: This property comes from the selectedActivity when a step is loaded in the instruction view
* startTime: This is of Date type and is recorded when a step is loaded in the instruction view
* stopTime: This is of Date type and is recorded when a participant completes or moves to a previous step


The CompletedActivityLog Class contains

* allCompletedActivities: This contains all the completed activities
This class also contains methods to load and save completed activities to and from a file archive

