Write test cases that we can work through manually at first and then (eventually) write end-to-end tests for.

From https://gaautobots.atlassian.net/browse/GEOD-499.

# Login / User rights

## Not logged in
1. Log out if in already
1. Open a site
1. **Expected:**
    * The form is populated
    * All headers are either blue indicating everything is pristine or red indicating there are invalid items contained. 
 But none is green indicating something is dirty.
    * All fields and buttons are disabled
    * Save and revert are disabled
    * There is a 'login' link

## Logged in as user that has edit rights to site 'A'
1. Log in as user that has edit rights to 'ADE1'
1. **Expected:**
    * Every field is enabled and can be edited
    * 'save' and 'revert' are disabled
    * There is a 'logout' link
1. Modify a field
1. **Expected:**
    * 'save' and 'revert' are enabled
1. Save the form
1. Reload 'ADE1'
1. **Expected:**
    * the field previously changed before has the changed value

# Single Item Group (0 to 1 exists)
* Site Owner and Site Data Source are the only instances of a single item group

## Create
1. Log in as user that has edit rights to 'ADE1'
1. **Assumption**: A Site Owner DOES NOT EXIST.  If one already exists delete it (perform test "Single Item group > Delete")
1. **Initial State** - 
    * The Group Header Bar with words "Site Owner" is blue to indicate it is pristine
    * The Group Header Bar only contains the words "Site Owner"
    * The Group Header Bar contains a button titled "New Site Owner"
    * The Group box contains the text "No information available for Site Owner"
1. Click 'New Site Owner'
1. **Expect**: 
    * The Group Header Bar is red/yellow to indicate it is invalid
    * The parent Site Information Bar is red
    * The 'Individual Name' field has a red ring
    * Below the 'Individual Name' field is the words "Field Required" in red
    * **(1)** There is a 'Cancel' button (see **Single Item Group > Create and Cancel**)
1. Type a name into the 'Individual Name' field 
1. **Expect**: 
    * The Group Header Bar is green to indicate it is dirty
    * The parent Site Information Bar is green
    * The 'Individual Name' field is green
    * The words "Field Required" have disappeared
    * The 'Cancel' button still exists
1. Click the 'Save' link
1. Click the 'YES' button in the save confirmation modal dialog
1. **Expect**: 
    * The Group Header Bar is blue to indicate it is pristine and valid
    * The parent Site Information Bar is blue
    * The 'Individual Name' field is white / clear
    * A 'Delete' button exists

## Create and Cancel
1. Follow  **Single Item Group > Create** up to **(1)**
1. Click 'Cancel'
1. **Expected:** 
    * The Group Header Bar with words "Site Owner" returns to blue to indicate it is pristine
    * The Group Header Bar only contains the words "Site Owner" - the text "(marked to delete)" on the bar OR underneath it has disappeared
    * The Group Header Bar contains a button titled "New Site Owner"
    * The Group box contains the text "No information available for Site Owner"

## Delete existing
1. Log in as user that has edit rights to 'ADE1'
1. **Assumption**: A Site Owner EXISTS.  If not create a new one (perform test "Single Item group > Create")
1. Click the delete button for Site Owner
1. Click the YES to confirm the delete
1. **Expected:** 
    * The Group Header Bar with words "Site Owner" is Green to indicate it is dirty
    * The Group Header Bar with words "Site Owner" contains the text "(marked to delete)" - OR this text is underneath the bar.  This may or may not change.
    * All fields are visible and disabled
    * The delete button is visible and disabled
1. Click the save link
1. **Expected:** 
    * The Group Header Bar with words "Site Owner" returns to blue to indicate it is pristine
    * The Group Header Bar only contains the words "Site Owner" - the text "(marked to delete)" on the bar OR underneath it has disappeared
    * The Group Header Bar contains a button titled "New Site Owner"
    * The Group box contains the text "No information available for Site Owner"

## Create and Delete in same session
1. Follow **Single Item Group > Create** to the end
1. Follow **Single Item Group > Delete** to the end

# Single Item Group (1 must exist)
* Site Metadata Custodian is the only instance

## Default and only state
1. Log in as user that has edit rights to 'ADE1'
1. **Expected:** 
    * The Site Metadata Custodian exists (may be blank)
    * There is no 'delete' button

# Multi-Item Group (0, 1 or more exists)
* Almost everything is a multi-item group:
    * Site Contacts
    * Site Data Centers
    * GNSS Receivers
    * GNSS Antennas
    * ... and everything else

## Create first item
1. Log in as user that has edit rights to 'ADE1'
1. **Assumptions**: 
    * We will work with GNSS Antennas
    * No GNSS Antennas EXIST.  If there are any, delete them (perform test "Multi-Item Group > Delete")
1. **Initial State** - 
    * The Group Header Bar contains the words "Group Antennas" (and no others)
    * The Group Header Bar is blue to indicate it is pristine
    * The Group Header Bar contains a button titled "New Antenna"
    * The Group box contains the text "No information available for GNSS Antenna"
1. Click 'New Site Antenna'
1. **Expect**: 
    * The Group Header Bar is red to indicate it is invalid
    * The Item Header Bar has appeared (is new)
    * The Item Header Bar is red/yellow to indicate it is invalid
    * The 'Antenna Reference Point' field  (and maybe others) has a red ring
    * Below the 'Antenna Reference Point' field is the words "Field Required" in red
    * The 'Date Installed' field is populated with the current date and time
    * The 'Date Installed' field is green indicating it is dirty
    * **(1)** There is a 'Cancel' button (see **Single Item Group > Create and Cancel first item**)
1. Type a name into the 'Individual Name' field 
1. **Expect**: 
    * The Group Header Bar is green to indicate it is dirty
    * The parent Site Information Bar is green
    * The 'Individual Name' field is green
    * The words "Field Required" have disappeared
    * The 'Cancel' button still exists
1. Click the 'Save' link
1. Click the 'YES' button in the save confirmation modal dialog
1. **Expect**: 
    * The Group Header Bar is blue to indicate it is pristine and valid
    * The parent Site Information Bar is blue
    * The 'Individual Name' field is white / clear
    * A 'Delete' button exists


## Create and Cancel first item
## Create and Cancel one of multiple items
## Delete first item
## Delete one of multiple items
