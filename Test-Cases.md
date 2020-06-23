# Test Cases

We have 2 different test types for this project : 

1. Testing The Models  
2. Testing The Views 

_Note : Both are created and run in the project NA_WebApp/Test folder_

## Model Tests

### Recipe Model Test:

  |Test Case ID|Test Scenario   | Test Steps| Test Data|Expected Results|Actual Results  |Pass/Fail |
  |--|--|--|--|--|--|--| 
  |TC1  |Create a Recipe   |1. Create a User <br> 2. Login <br> 3. Create Recipe Basics |**User Data :** <br> username='özgecangal@no.com' <br> password='987654321OZ' <br> **Recipe Data :** <br> title="test recipe" <br> description="test recipe desc" <br> prepTime=10 <br> cookTime=20 <br> difficulity=1 <br> instructions="test instructions" <br> portions=4|- Login with test user succeed <br> - Recipe Basics Created |As Expected|Pass|


## View Tests

### Profile View Test:

  |Test Case ID|Test Scenario   | Test Steps| Test Data|Expected Results|Actual Results  |Pass/Fail |
  |--|--|--|--|--|--|--| 
  |TC2  |Browse My Profile  |1. Create a User <br> 2. Login <br> 3. Browse User's Profile Page |**User Data :** <br> username='test1@no.com' <br> password='987654321ts' <br> |- Login with test user succeed <br> - HTTP Status Code 200 Recieved - 'profile.html' <br> - Template Used by View |As Expected|Pass|


## Results : 

      $ python manage.py test

      Creating test database for alias 'default'...
      System check identified no issues (0 silenced).
      ..Saved User name : test1@no.com
      Is Log-in Succeed ?: True
     We got from '/auth/profile'  -> status code : 200
     .
     ----------------------------------------------------------------------
     Ran 3 tests in 0.856s

     OK
     Destroying test database for alias 'default'...
 




   
 