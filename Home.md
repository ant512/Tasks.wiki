# Tasks

## Summary

* C# library for .NET4.
* Calculates start/end dates for tasks in a Gantt-chart like structure.
* Released under MIT (X11) licence.

## Overview of Functionality

* Projects are modelled as a collection of tasks and subtasks, with dependencies between them.
* Tasks can have n levels of subtasks.
* Supported dependency types are start-to-start, finish-to-finish, start-to-finish, finish-to-start, fixed-start and fixed-finish.
* Start and end dates of tasks are calculated automatically.
* Dates take into account a working week as defined by the [[http://bitbucket.org/ant512/workingweek|Working Week library]].

=== Documentation ===

* [[What_it_Does|What it Does]]
* [[Creating_a_Project|Creating a Project]]