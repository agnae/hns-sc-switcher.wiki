This is an toy example of using windows task scheduler. The intricacies of setting up the task to run as a different user or setting up the running users to be able to run tasks while logged out is not explored in this example. 

This example is just for how to switch the miners specified in appsettings.json to HNS at 1:00 PM daily. 

1. Open up the Task Scheduler

![hnssc_0taskschedulerapp](https://user-images.githubusercontent.com/4912057/210184350-a3d99d4b-277c-4458-85a8-471def9d29bd.jpeg)

2. In the actions pane, choose "Create Task..." 

![hnssc_1actionspane](https://user-images.githubusercontent.com/4912057/210184358-4dfcd659-ac37-4a65-9505-8dc7cc209809.jpeg)

3. Give the task a name and description

![hnssc_2createtask_general](https://user-images.githubusercontent.com/4912057/210184372-e48e8df2-3e4d-4d12-adf1-67d0e1fa902a.jpeg)

4. Go to the triggers tab and add a new trigger. You can configure multiple triggers.

![hnssc_3triggerschedule](https://user-images.githubusercontent.com/4912057/210184373-9fb66237-83e5-49c1-826f-25d135e6b3d7.jpeg)

5. Go to actions tab and add an action. Only 1 action should be added here. Browse to hns-sc-switcher.exe and select it as the program/script. In the arguments, specify "HNS" or "SC" (without quotes) as the argument. 

![hnssc_4newaction](https://user-images.githubusercontent.com/4912057/210184396-6816008a-d05c-4da8-99d2-6a92f1fb5581.jpeg)

6. Save it! It should then appear in the list. At the time it is scheduled to run you will see a command window appear with some output.

![hnssc_5output](https://user-images.githubusercontent.com/4912057/210184497-187a4194-272f-4c49-b512-2dd2cd271a25.jpeg)

Repeat by adding another task for switching back.


