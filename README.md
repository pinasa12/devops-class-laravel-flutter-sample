# DevOps Conception Class
- Student: [Name]

## Lesson 2: My CI/CD pipeline
- Project: [Flutter app + Laravel API]
- Trigger: [Push to practice branch]
- Target: [Staging + test device]

### Pipeline design
Code -> Test -> Build -> Release -> Deploy
1. Code: [Build the username/password input form in Flutter and create the POST /api/login validation endpoint in Laravel.
] | [Developer] | [Committed source code] | [auto/manual]
2. Test: [Test login with valid credentials (returns auth token) and invalid credentials(returns 401 error.)] | [Developer/Tester] | [Test results] | [auto/manual]
3. Build: [Tag version v1.0 in Git and build the Flutter APK.] | [Developer] | [Tagged code + APK] | [auto/manual]
4. Release: [Try logging in on the device and report usability issues.] | [Tester/Developer] | [Improvement issue] | [auto/manual]
5. Deploy: [Deploy the Laravel login API to staging and install the APK on a test phone.] | [Operations/Tester] | [Running test app] | [auto/manual]
### Controls
On test/build failure: ... | Release approval by: ...
After deployment, check: ... | If it fails: ...
Feedback for the next change: ...
Optional drawing: ![My pipeline](pipeline.png)
