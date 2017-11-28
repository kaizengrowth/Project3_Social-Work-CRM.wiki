# What is working
1. Student Registration "works"
* User is able to register
* New user successfully writes to students table
* Redirect upon completion of register doesn't work-returns a 404 (but manually typing in the path works...same exact info)
2. Student Profile Container renders with student profile, resources/intake.
3. Intake form renders for input 

# What still needs troubleshooting
1.  Registration Form:
* Redirect from registration completion to student/email path

2. Intake Form:
* Date field is doesn't allow for input and keeps resetting whether manual type or calendar click.
* Does not write to the table-no intake answers are captured, therefor no resources are rendered.

# What still needs to be done
1.  Authentication
2.  Page View Permissions / conditional render
3.  Resources-Conditional render based on boolean inputs in Intake Form
4.  CSS

# Tonight:
* Registration CR(done-ish?) UD (NTB done)
* Intake CRUD (NTB done)

# Tomorrow:
Auth
Social Worker/Dashboard View buildout

# Issue: We keep doing Authentication concurrent with Express/React buildout and every time we make progress on one, the other breaks.  Should we pause Authentication until we have full CRUD?