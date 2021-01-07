Welcome to the misc-batch-scripts wiki!

# Stand Up
This is batch script, so it will only work for Windows.

* Go to Task Scheduler.

* Under actions, Create A Task

### General

Name: Stand Up
* Run only when user is logged on

### Trigger
* New Trigger

Begin task: At log on

Delay task: 1 hour (I would recommend a half hour to hour delay, so you aren't prompted to stand up when you log in)

Repeat task every: 1 hour for duration of: Indefinitely 

### Action

* New  Action

Action: Start a program

Program/Script: [File path where you put StandUp.bat]


* All done! Click ok. The program will now start next time you log in.

## Dad Joke
Why did the Scarecrow get a promotion?
Because he was outstanding in his field.