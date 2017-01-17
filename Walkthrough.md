### Administration Screen (attendedcheckin/admin)

![admin_grouptypes](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/admin_grouptypes.png)

The first page you come to when you launch check-in is the administration screen.  This page will display all the Check-in Areas configured for your current Kiosk (Device), based on that Kiosk's Location.  This can include children's check-in areas as well as serving group check-in areas.  Select the desired Areas, then click the Next arrow (at the top right).

The selections you make on this page will be remembered for future check-in sessions.  If you want a test Label to print on the printer configured for this Kiosk, press Ctrl + Shift + I.  The test label content can be set in [Configuration](../wiki/configuration).

```
Note: For security reasons, Attended Check-in requires a Rock administrator to preconfigure a device. 
Your device's IP, Name, and Location are included beneath the Check-in Areas. If you visit the page on 
an unknown device, you'll get a message "This device has not been set up for check-in".

If your check-in process allows the attendant to select a device manually, you can use the stock Admin
block on the Attended Check-in > Administration page instead.
```



### Search Screen (attendedcheckin/search)

![search_namephone](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/search_namephone.png)

This is the default screen in Attended Check-in and will be ready for the attendant to search at any time.  The placeholder text and number pad visibility are determined by your Check-in Area's settings for Search Type: Phone Number, Name, or Name & Phone.  Enter a name or phone number to search and click the Next arrow.

```
Note: The Search page uses your Check-in Area's setting for Refresh Interval (under Advanced Settings) 
to refresh the page and check for active schedules.  The default value is 10 seconds, which is faster 
than most check-in attendants will be able to type when searching by name.  You may want to increase 
this to 60 seconds or more.
```



### Family Select Screen (attendedcheckin/family)

![family_searchresult](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/family_searchresult.png)

This screen will list the families and people that match the name or phone number you entered on the previous screen.  If your organization has multiple sites, families will be sorted first by those that match the current Kiosk's campus.  Select the family you wish to check in, then any family members eligible to check-in at this Kiosk will display in the second column.  If there are visitors associated with the family, they'll be displayed in the third column.  Select (or unselect) the desired people to check-in, then click the Next arrow.

```
Note: By default, family members are pre-selected to reduce check-in time (shown in bright red for 
the theme used above).  However, visitors are never pre-selected.
```

By default the Add Visitor / Add Person / Add Family buttons are enabled, but you can disable them in the page [Configuration](#Configuration).



### Family Select Screen > Add Visitor / Add Person

![family_addperson](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/family_addperson.png)

This screen allows you to add a visitor during the check-in process.  Entering at least a First and Last Name will check for anyone that already exists by that criteria in your database.  If an existing person is found, click `Add` to create a check-in relationship with the currently selected family.  If you're sure the person isn't a duplicate, click `None of these, add a new person`.

```
Note: the Add Person screen behaves exactly the same way as Add Visitor, except it will add the new 
or selected person as a family member instead of a visitor.
```



### Family Select Screen > Add Family

![family_addfamily](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/family_addfamily.png)

This screen allows you to add a new family during the check-in process.  Enter at least a First Name, Last Name, and Gender for each person, plus any known information, then click `Save`.  If the family has more than 4 people, clicking `Next`  will save the current family members and give you room to add 4 more.

```
Note: Due to limited screen real estate, only the basic fields needed for check-in are visible on 
the Add Person and Add Family screens.  Allergies and legal notes can be entered from a later screen.  
You should have an additional form or process that captures helpful fields like Email, Address, and 
Phone Number.
```

If your organization has multiple sites, the current Kiosk's campus will be used as the new family's campus.



### Confirmation Screen (attendedcheckin/confirm)

![confirm_kidassignment](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/confirm_kidassignment.png)

This screen shows the intelligent assignments given to all the people selected from the previous page.  If all the assignments are correct, click `Print All` to print labels or complete the check-in process by clicking the Next arrow.

If any assignments are incorrect, click `Edit` to go to the Activity Select screen.  If you want to generate a single label for a particular assignment, click `Print` on that assignment.  If you want to remove an assignment, click `Delete` on that assignment.

```
Note: In a perfect world, clicking Print on a single assignment would only check in that specific 
person and generate a single label.  Instead, everyone is checked in with their current assignment.  
This is a known limitation with the label printing action but is necessary to support families that 
need the same security code on all their labels.
```

Once you click `Print` or `Print All`,  everyone currently visible will be checked in with their current assignment(s).  A checkmark will be displayed next to the assignment indicating that person has been checked in.  The checkmark will be displayed at check-in for as long as the selected schedule is open.

![confirm_kidcheckedin](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/confirm_kidcheckedin.png)

Once a person has been checked in, clicking `Delete` on their assignment will either mark them as "checked out" or remove the assignment completely.  See [Configuration](#Configuration) for more details.

```
Note: If you've configured your Kiosk with server printing and the printer is offline, a message 
with the printer IP will be displayed next to Print All indicating that printer couldn't be reached.
```



### Activity Select Screen (attendedcheckin/activity)

![activity_selectmultiple](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/activity_selectmultiple.png)

This screen lists all open areas, locations, and schedules configured for the current Kiosk, even those that were automatically filtered out for the current person.  This allows the attendant to override a room assignment by request.  The Schedule column will show a count of how many people are checked into that assignment combination.  

If a new or existing assignment is incorrect, click the `X` button to remove it.



### Activity Select > Edit Info

![activity_editinfo](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/activity_editinfo.png)

This screen allows you to edit a person's biological information or add a note or allergy to their label.  You will need to have the note and allergy fields added to your check-in label for them to print.

Once your edits are complete, click Save to update the person.  Then finish the activity selection process and return to the Confirmation screen by clicking the Next arrow.

```
Note: Due to various check-in structures and processes, Attended Check-in allows you to check-in to 
multiple assignments at the same service time.  For example, someone could have a greeting assignment 
for the beginning of a 10am service, as well as a care assignment for the end of the service.  You 
should always confirm assignments for accuracy.
```