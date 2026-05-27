# Why
Honestly, I wrote tests because I wanted to make sure the core API routes worked correctly before deploying to production. With a job matching app, bugs in the wrong place, like saving the wrong application status or activating the wrong resume version, would directly affect the user's job search data. That felt worth protecting.

I also wanted to understand what professional testing looks like in a real codebase. I had experience with JUnit from my Android project at university, but I had never written tests for a web API before. Learning Vitest was a natural next step.
# What
I focused on the API routes rather than the UI because that's where the critical business logic lives. The UI can look wrong, and a user will notice immediately, but a bug in the API can silently corrupt data without anyone knowing.
The 8 test files cover:

* Resume versions: making sure only authenticated users can access their versions
* Application status: verifying all 6 valid statuses are accepted, and the status can be cleared
* Resume activation: confirming that activating a version updates the user's resume text, URL, and skills correctly
* Onboarding: checking that industry, location, and job type data saves correctly and sets onboardingComplete to true
* Profile: testing GET, PATCH, and DELETE on the user profile and the hasPassword flag for Google users
* Password change: verifying bcrypt comparison, wrong password rejection, and that new passwords are hashed before saving
* Skills: testing add, remove, duplicate handling, null skills, and empty list edge cases
* Cover letter: mocking the Claude API to test generation, markdown stripping, and save functionality

## Screenshot
`npm run test:run`

<img width="683" height="414" alt="image" src="https://github.com/user-attachments/assets/f346ef73-b607-4917-87b0-5d044ca83fa3" />

All test cases passed!
