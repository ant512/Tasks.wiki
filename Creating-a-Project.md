## Defining a Working Week

The first thing to do when creating a project is to define a working week.  More information on this can be found on the Working Week library's [[https://bitbucket.org/ant512/tasks/wiki/Home|wiki]], but for now here's a simple 9:30am-5:30pm working week:

    var week = new WorkingWeek.Week();

    week.AddShift(DayOfWeek.Monday, 9, 30, 0, 0, new TimeSpan(0, 3, 0, 0, 0));
    week.AddShift(DayOfWeek.Monday, 13, 30, 0, 0, new TimeSpan(0, 4, 0, 0, 0));

    week.AddShift(DayOfWeek.Tuesday, 9, 30, 0, 0, new TimeSpan(0, 3, 0, 0, 0));
    week.AddShift(DayOfWeek.Tuesday, 13, 30, 0, 0, new TimeSpan(0, 4, 0, 0, 0));

    week.AddShift(DayOfWeek.Wednesday, 9, 30, 0, 0, new TimeSpan(0, 3, 0, 0, 0));
    week.AddShift(DayOfWeek.Wednesday, 13, 30, 0, 0, new TimeSpan(0, 4, 0, 0, 0));

    week.AddShift(DayOfWeek.Thursday, 9, 30, 0, 0, new TimeSpan(0, 3, 0, 0, 0));
    week.AddShift(DayOfWeek.Thursday, 13, 30, 0, 0, new TimeSpan(0, 4, 0, 0, 0));

    week.AddShift(DayOfWeek.Friday, 9, 30, 0, 0, new TimeSpan(0, 3, 0, 0, 0));
    week.AddShift(DayOfWeek.Friday, 13, 30, 0, 0, new TimeSpan(0, 4, 0, 0, 0));

There are two shifts on each day.  The first starts at 9:30am and stops 3 hours later (at 12:30pm) for lunch.  The second shift starts at 1:30pm and stops 4 hours later (at 5:30pm).

## Creating a Project Object

Now that we have our working week, we can create a new Project object:

    var project = new Project("Test Project", new DateTime(2011, 1, 4, 9, 30, 0, 0), week);

This project is called "Test Project", and will begin on 2011-04-01 at 9:30am.  It uses the working week we've already defined.

## Creating Tasks

Our project doesn't do much at the moment.  For it to be any use, we need to create some tasks.  In the code snippet below, we create 3 new tasks and add them to the project:

    var task1 = new Tasks.Task("Phase 1");
    var task2 = new Tasks.Task("Phase 2");
    var task3 = new Tasks.Task("Test Task", new TimeSpan(4 * 7, 0, 0));

    project.AddTask(task1);
    project.AddTask(task2);
    project.AddTask(task3);

The parameters passed to the Task constructor should be fairly self-explanatory.  The first is the task's name ("Phase 1", "Test Task", etc).  The second is the duration of the task.

You might have noticed that the first two tasks do not have a duration specified.  The last task has a duration of 4 * 7 hours (ie. 4 days, as we have a 7-hour standard working day defined in our working week), but the first two have a duration of 0 ticks.  This is because these two tasks are intended to store sub-tasks.  Microsoft Project would call these "summary tasks"; other software might call them "phases".  Their duration is determined by the subtasks that they contain.  Let's add some subtasks to these phases.

## Adding Subtasks

In the code below, we define a few new tasks and add them as subtasks to the task1 and task2 we created above.

    var task1_1 = new Tasks.Task("Part 1", new TimeSpan(4 * 7, 0, 0));
    var task1_2 = new Tasks.Task("Part 2", new TimeSpan(10 * 7, 0, 0));

    var task2_1 = new Tasks.Task("A Task", new TimeSpan(10 * 7, 0, 0));

    task1.AddChild(task1_1);
    task1.AddChild(task1_2);

    task2.AddChild(task2_1);

Again, it should be obvious what's happening here.  We create 3 new tasks and them add them as children to tasks task1 and task2.  Note that, for each set of subtasks, the order number starts again at 1.  task1_1 is, therefore, the first child of task1, whilst task1_2 is the second child.

## Creating Dependencies

This is where things get tricky.  Suppose that task1_2 can only start when task1_1 ends.  We can say:

*"The start of task1_2 is **dependent** on the end of task1_1."*

The library allows us to model this relationship by creating a new object that links the two tasks:

    task1_2.AddDependency(new Tasks.FinishToStartDependency(task1_1, new TimeSpan(0)));

task1_2 is **dependent on** task1_1, so we add the new dependency to task1_2.  The constructor expects to receive two parameters - the task that the dependency depends on (therefore, task1_1) and a lag between the two tasks.  In this case we do not specify a lag, but we could set up the dependency so that task1_2 starts 2 hours after task1_1 ends (for example).

If task1_2 starts when task1_1 ends, you might be wondering when task1_1 itself starts.  task1_1's start date will match the start date of its parent task (task1), which is the start date of the project.  We set that to 2011-04-01 at 9:30am when we created the new Project object.

Dependencies can be created between any tasks within the project.  Tasks can be dependent on subtasks, which can in turn be dependent on other tasks.  It does not matter if tasks that depend on each other have different parent tasks.

The only proviso is that tasks cannot have "circular" dependencies.  Suppose we made task1_1 dependent on task1_2 and task2_1 dependent on task1_1.  We can never know when either task will start, because the dependencies go around in a circle.  task1_1 starts when task1_2 ends, which starts when task1_1 ends, which starts when task1_2 ends, ad infinitum.

**The library currently does not try to prevent nor detect circular dependencies.**

It does, however, throw an exception if an attempt is made to make a child dependent on one of its ancestors, or vice versa.

## Calculating Dates

So far, we have:

* Defined a working week;
* Created a project;
* Added tasks to the project;
* Added subtasks;
* Created dependencies.

Before our project is ready to go, we need to perform one final step: Ensure that the start and end dates of each task are accurate.  To do this, we just need to call one method on the project object:

    project.RecalculateDates();

This method call will iteratively recalculate all dates within the project.  It must be called manually whenever a set of changes to a project's tasks has been made.  It is a fairly complex operation, so having it called automatically would be a waste of CPU time.

Once this method has been called, the project will be ready to go.  The dependencies between tasks will have been resolved and each task will have its correct start and end dates.