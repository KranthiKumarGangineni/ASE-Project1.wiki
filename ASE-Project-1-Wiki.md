Professor : YugYung Lee

WIKI Link: https://github.com/KranthiKumarGangineni/ASE-Project1/wiki/ASE-Project-1-Wiki

**Team Member 1:**

`Name: Kranthi Kumar Gangineni`

`Mail Id: kgh68@mail.umkc.edu`

`Class Id : 6`

`Contribution: Mobile App Implementation, Creating Class Diagram, Wireframes and Mockups, Deploying App to mobile`

**Team Member 2:**

`Name : Linga Sai Yuvesh Venketa Kotiala`

`Mail Id: lkbqc@mail.umkc.edu`

`Class Id : 14`

`Contribution: Mobile App Implementation, Wrote User Story 1, Deployment of App to Smartphone, Lookup for Services to Use`


**Team member3:**

` Name: Sree Naga Sayana`

`Class ID : 33`

`Mail ID: ssmbg@mail.umkc.edu`

`Contribution: Mobile App Implementation, Created Use Case Diagram, Deployment of App to Smartphone, Created Wireframes and Mockups`

**Team member4:**

` Name: Hari Manasa Ganganagunta`

`Class ID : 5`

`Mail ID: hgq2v@mail.umkc.edu`

`Contribution: Mobile App Implementation, Wrote Unit Testing Cases, Done Unit Testing in Emulator and Mobile, API search`

***
**Implementation using Android:**
***

Created a Login, Register, Shopping Screens using Android.

**1) Login Screen-**

Login Activity is Created -> Added Background Images, Developed UI for Login Screen like below with Validations,


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/LoginUI.png)


**2) Validations for Login Screen,**


       // OnClick of Login
    `public void login(View view) {
        // Basic Validations.
        if (!(returnValidationForField(loginEmail) && returnValidationForField(loginPassword))) {
            errorText.setText("Fields cannot be empty");
            errorText.setVisibility(View.VISIBLE);
        } else if (!(loginEmail.getText().toString().equalsIgnoreCase("Kranthi") && loginPassword.getText().toString().equals("krithika"))) {
            errorText.setText("Invalid Credentials, Please try with Valid Ones");
            errorText.setVisibility(View.VISIBLE);
        } else {
            Intent pageRedirect = new Intent(LoginScreen.this, ShoppingScreen.class);
            startActivity(pageRedirect);
        }
    }

    // Common Method for Checking Not Null, StringUtils Empty
    private boolean returnValidationForField(EditText text) {
        if (text != null && StringUtils.isNotBlank(text.getText().toString())) {
            return true;
        }
        return false;
    }`


Validating for Empty, Invalid Credentials are done as above.

**3) Adding Required Jar for StringUtils Jar mentioned above.**


`compile 'org.apache.commons:commons-lang3:3.6'`


**4) If Fields are empty or Login Credentials are Invalid, Error scenarios will be like below, Invisible Error Text will be displayed if any error in Login Screen.**

**Fields Empty:**
***


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/LoginFieldsEmptyError.png)


**Invalid Credentials:**
***

![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/LoginInvalidCredentials.png)


**5) On SignUp Click, Registration UI will be like below,**


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/RegisterUI.png)



**6) Validations for Registration Screen are done like below,**


     `public void registerUser(View view) {
        // Do Basic Validations.
        System.out.println(registerFirstName.getText().toString() + "," + registerLastName.getText().toString() + "," +
                registerEmail.getText().toString() + "," + registerPassword.getText().toString() + "," +
                registerConfirmPassword.getText().toString());
        if (!(returnValidationForField(registerFirstName)
                && returnValidationForField(registerLastName)
                && returnValidationForField(registerEmail)
                && returnValidationForField(registerPassword)
                && returnValidationForField(registerConfirmPassword))) {
            displayText.setText("Please fill all the fields,Fields cannot be empty");
            displayText.setVisibility(View.VISIBLE);
        } else if (!registerPassword.getText().toString().equals(registerConfirmPassword.getText().toString())) {
            displayText.setText("Password & Confirm passwords should match");
            displayText.setVisibility(View.VISIBLE);
        } else if (!Pattern.matches(EMAIL_PATTERN, registerEmail.getText().toString())) {
            displayText.setText("Please enter Valid Email,Ex: Kranthi@gmail.com");
            displayText.setVisibility(View.VISIBLE);
        } else {
            // Setting Successful Message
            displayText.setText("You '" + registerEmail.getText().toString() + "' have successfully signed up, LOGIN to continue");
            displayText.setVisibility(View.VISIBLE);
        }
    }

    // Common Method for Checking Not Null, StringUtils Empty
    private boolean returnValidationForField(EditText text) {
        if (text != null && StringUtils.isNotBlank(text.getText().toString())) {
            return true;
        }
        return false;
    }`


**7) Error Scenarios for above Code are shown Below,**

**Empty Fields**
***


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/RegisterEmptyFields.png)


**Invalid Email Format**
***


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/EmailValidation.png)


**Passwords Mismatch**
***


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/RegPasswordMismatch.png)


**8) On Successful Registration,**


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/MobileSuccessfulReg.jpg)



_9) On Click of LOGIN in Register Screen, Navigation will lead to Login Page again._


**10) On Successful Login, Shopping UI will be displayed like below.**
***


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/ShoppingUI.png)


**11) On LogOut Click, again LogIn screen will be displayed.**


***
_**Detail Design of Features (using tools)**_
***

**1) Wireframes and Mockup,**


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/WireFramesMockup.PNG)


**2) Class Diagram for the App**

![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/ClassDiagram.png)


**3) User Story for Login/Register UI**
Link with Full UserStory: 


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/UserStory.PNG)


**4) Use Case for Increment1**


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/UseCase1.png)



***
**Testing**
***


**1) Unit Test Case**


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/UnitTestCases.PNG)


**2) Unit Testing Results of Android App**


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/UnitTestResults.PNG)


Unit Testing is done in both Emulator and Android Mobile as well.


***
**Deployment**
***

**1) Deployment to Mobile,**


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/RunningInSmartPhone.PNG)


**Sample Deployment done on Android Mobile:**

**LoginUI**
***


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/MobileLoginUI.jpg)



**RegisterUI***
***


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/MobileRegisterUI.jpg)


Other validations are done same as above and those worked fine.


**2) Issues Created/Closed**
***


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/BoardsIssues.PNG)


**3) ZenHub BurnDown chart for the Issues Created.**
***

![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/ZenHubReport.PNG)


***
**Project Management**
***

![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment1/Documentation/ContributorsChart.PNG)



Detailed Contribution are mentioned at the Top of the WIKI.

***
**Bibliography**
***

https://www.tutorialspoint.com/android/android_login_screen.htm

https://creately.com/app/

http://www.yodiz.com/blog/writing-user-stories-examples-and-templates-in-agile-methodologies/


***
**RESTFul API/Services**

http://api2.bigoven.com/ 

http://developer.groceryserver.com/ 

http://www.programmableweb.com/api/smartpea-grocery/ 

