
In Rock, the Workflow engine is a crucial part of any automated process, and Attended Check-in is no different. If you haven't read the Rock [Workflow Guide](http://www.rockrms.com/Rock/Book/12/99), start there to get a good understanding of workflows.  The list below highlights specific Attended Check-in workflow actions.

### Overview

Attended Check-in uses almost all of the same actions as unattended check-in.  However, intelligent assignments and ability to override a location require a different activity and action order.

![workflow_overview](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/workflow_overview.png)

### Family Search

This workflow activity finds any family that matches the name or number that was entered into the Search bar.  It will run when you click the Next button on the Search screen.

![workflow_familysearch](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/workflow_familysearch.png)

### Person Search

This workflow activity finds all members of the currently selected family, as well as any related visitors, then filters their check-in groups by Special Needs, Grade, and Age.  It will run whenever a family is selected on the Family screen, including when the page is first loaded.

![workflow_personsearch](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/workflow_personsearch.png)

```
Note: By default, only Groups that are selected are loaded, but we need to Load All Groups to be 
able to determine assignment eligibility.  You also don't want to Remove Groups, as the attendant 
may need to override an assignment to pick a Group that's technically ineligible.
```

### Activity Search

This activity loads the locations and schedules for each person, then create an intelligent assignment.  If a person's Grouptype is eligible for Room Balancing, `Select By Multiple Attended` and `Select By Best Fit` will calculate the lowest attended eligible group or location.  If you have an "in-between service" group or location, add the name to Excluded Locations.

This activity will run when you click the Next button on the Family screen.

![workflow_activitysearch](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/workflow_activitysearch.png)

```
Note: By default, only Locations and Schedules that are selected are loaded, but we need to Load All 
to be able to determine eligibility. However, you do want to Remove inactive locations as no attendant 
should be choosing an assignment to an inactive Location.
```

### Save Attendance

This activity generates a security code and saves an Attendance record for each selected Person, Group, Location, and Schedule.  It will run whenever you click Print, Print All, or Next from the Confirmation screen.

![workflow_saveattendance](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/workflow_saveattendance.png)

```
Note: If you navigate Back to the Confirmation screen and click Print or Print All, this activity 
will generate a new security code for the label.  If you have Use Same Code for Family selected in 
your check-in area, this will create inconsistencies between the family members' security codes.
```



### Create Labels

This activity generates labels with their merge fields for each selected person.  It will run when you click Print or Print All from the Confirmation screen.

![workflow_createlabels](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/workflow_createlabels.png)

