Since Attended Check-in is a plugin, configuration is controlled through the [Workflow](../wiki/workflow) or contained in the Block Settings for each page.  The list below documents what Block settings are available for each page.

You can access these settings from `Admin Tools > CMS Configuration > Page Map`, expanding the Attended Check-in section, expanding the Page, then clicking the Gear icon for the Block.

### Administration Screen

![cms_admin](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/cms_admin.png)

- Enable Kiosk Match By Name

  By default, Kiosk devices are matched by IP address.  This option enforces higher security for Kiosk devices by also requiring the Name to match.

- Test Label Content

  This field contains the ZPL content to send to the printer configured for this Kiosk.  This does require a printer configured for Server printing.  If you want to preview or adjust this content, use the [Labelary Viewer](http://labelary.com/viewer.html).

```
Note: The Home and Previous Page navigation options are visible for each check-in page, but the 
page order is specific and should not be changed.
```



### Search Screen

![cms_search](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/cms_search.png)

- Show Key Pad

  By default the number pad keypad only displays if the Kiosk check-in area is set to Search by Number.  If you want to display it or hide it at other times, change this option.

  ​

### Family Select Screen

![cms_family](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/cms_family.png)

- Default Connection Status

  By default, a new Visitor, new Person, or new Family is added with a status of Visitor.  If you want them to have a custom status like "New from Check-in", select that option here.

- Enable Add Buttons

  Toggle this option if you don't want the check-in attendant to be able to add Visitors, People, or Families.

- "Not Found" Text

  This text is displayed when no families are found for the number or name entered in the Search box.

- Special Needs Attribute

  Select the Person Attribute that you want to use when the `Special Needs?` checkbox is selected from the Add Visitor/Add Family screen.

```
Note: If a family is found, but no one in the family is eligible to check-in at the current Kiosk, 
a "No family member(s) are eligible for check-in" message will be displayed.
```



### Confirmation Screen

![cms_confirm](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/cms_confirm.png)

- Designated Single Label

  This option limits the number of tags that are printed for family check-in.  For example, for a multi-child family, multiple Parent labels would be printed if all your child grouptypes were configured with a Parent label.  If you select the Parent label from this option, only a single Parent label would be printed with multiple child labels.

- Display Age/Grade

  This option toggles the display of a child's age or grade on the Confirmation screen (can help highlight incorrect biological information or help override incorrect assignments).

- Display Group Names

  By default, the Location names are displayed on the Confirmation screen.  This is best for a 1:M or M:M Group to Location check-in configuration.  However, if your organization isn't multi-site, or you use a single Location as a catch-all for every Group (M:1), you'll want to display the Group name instead.

- Print Individual Labels

  The standard check-in behavior assumes you want a label that contains *all* of that person's assignments.  Toggle this option if you want a label printed for *each* of that person's assignments.

- Remove Attendance on Checkout

  By default, Attended Check-in "checks out" a person when their assignment is removed, meaning their Attendance record will be marked with an EndDate timestamp.  Toggle this option if you want to completely remove the assignment on checkout (helpful for error-prone attendants).

  ​

### Activity Select Screen

![cms_activity](https://raw.githubusercontent.com/NewSpring/rock-attended-checkin/master/Images/cms_activity.png)

- Display Group Names

  By default, the Location names are displayed on the Activity Select screen.  This is best for a 1:M or M:M Group to Location check-in configuration.  However, if your organization isn't multi-site, or you use a single Location as a catch-all for every Group (M:1), you'll want to display the Group name instead.

- Special Needs Attribute

  Select the Person Attribute that you want to use when the `Special Needs?` checkbox is selected from the Edit Info screen.

- Remove Attendance on Checkout

  By default, Attended Check-in "checks out" a person when their assignment is removed, meaning their Attendance record will be marked with an EndDate timestamp.  Toggle this option if you want to completely remove the assignment on checkout (helpful for error-prone attendants).
