1. Functional Test Cases
TC-01: Successful biometric authentication

Precondition:
User biometric is enrolled

Steps:

Open the application

Select Login using Biometrics

Provide valid biometric input

Expected Result:
User is authenticated successfully

TC-02: Failed authentication with invalid biometric

Steps:

Open the application

Select Login using Biometrics

Use an unregistered fingerprint/face

Expected Result:
Authentication fails and error message is shown

TC-03: Biometric authentication cancellation

Steps:

Start biometric authentication

Cancel the biometric prompt

Expected Result:
Authentication is cancelled and user remains logged out

TC-04: Exceed maximum biometric attempts

Steps:

Attempt biometric login with invalid input repeatedly until limit is reached

Expected Result:
Biometric authentication is locked and alternate login is prompted

TC-05: Fallback to PIN/Password

Steps:

Fail biometric authentication multiple times

Select Use PIN/Password

Expected Result:
User can log in using alternate authentication

2. Enrollment Test Cases
TC-06: Successful biometric enrollment

Steps:

Navigate to biometric setup

Register biometric data as instructed

Expected Result:
Biometric is enrolled successfully

TC-07: Enrollment with partial biometric input

Steps:

Start enrollment

Provide incomplete fingerprint/face scan

Expected Result:
System requests re-scan or shows error

TC-08: Cancel biometric enrollment

Steps: