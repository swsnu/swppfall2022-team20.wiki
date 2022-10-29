# Stylestagram<br />

## Project Requirements and Specification<br />

### 29/10/2022, Rev. 1.0 - initial version<br />

### System Architecture

<img width="860" alt="image" src="https://user-images.githubusercontent.com/76721027/198815142-cc972ce6-ad09-44e7-9ec9-85a16e324b94.png">

### Design Details

#### Model
![image](https://user-images.githubusercontent.com/112601343/198814894-0d2628f8-f396-4146-9f34-b0bfa968d110.png)

##### Class Detail

User
-	ID varchar primary key
-	username varchar
-	email varchar
-	chest_size int
-	waist_size int
-	thigh_size int
-	calf_size int

clothes
-	ID int primary key
-	style varchar (like pants, shirt, sweater…)
-	brand varchar
-	price int
-	URL varchar
-	analytics varchar
-	Photo char (route of photo file)

color
-	color_name varchar primary key (color code)
-	color_code char

pants_size (can add OO_size class for concluding other clothes)
-	waist_size int
-	hip_size int
-	thigh_size int
-	calf_size int
-	rise int
-	inseam int

review
-	ID int primary key
-	upload_time Datetime
-	content varchar
-	photo varchar (route of photo file)

comment
-	ID int primary key
-	upload_time Datetime
-	content varchar


#### View
![슬라이드1](https://user-images.githubusercontent.com/61084897/198814312-f17b3877-22d8-4e03-8d83-72b6826f7785.JPG)
![슬라이드2](https://user-images.githubusercontent.com/61084897/198814342-1fb2a6c2-6337-4af3-86fd-c56ce05c38ce.JPG)
The functionality and the requirement for each page are described as below.
1. Register page(‘/signup’)
- sign up new user
- get ID, pwd, nickname, email, body size as user inputs
2. Login page(‘/signin’)
- Sign in user
- click register, can navigate to register page
- After fill the ID and PWD, can navigate to main page
3. Main page(‘/’)
- Showing recommended pants picture by inputted size
- If clicked, clicked pants is modal on main page
- If click visit, you can go to shop site
- If click back, navigate to picture list
- It click add review, can add review by modal
4. item_reviews page(‘/:id/review’)
- Showing the reviews of clicked pants
- If click the review, can see the review image
- By clicking create comment, you can create the comment
5. Scrapped item page(‘/scrap’)
- Can see the scrapped item that you like
- Can be navigated here by click scrapped item
- By click home, can navigate to main
- By click profile, can navigate to user profile
6. profile(‘/profile’)
- Can see your ID, nickname, email, body size
- Can be navigated here by click profile or size on user profile
- Click next or back, can navigate user profile or body size


#### Controller
1. Register
<img width="788" alt="image" src="https://user-images.githubusercontent.com/76721027/198813579-5d736e51-baa2-4016-968f-ddcebf015115.png">

2. Main page rendering
<img width="795" alt="image" src="https://user-images.githubusercontent.com/76721027/198813651-f0100530-16e6-40a5-8988-09dc4586a85f.png">

3. Item Profile page rendering
<img width="775" alt="image" src="https://user-images.githubusercontent.com/76721027/198813668-7113fa6b-51f0-4afe-ab08-725b3f59e7ca.png">

4. Item Review page rendering
<img width="788" alt="image" src="https://user-images.githubusercontent.com/76721027/198813679-7ec73211-2d27-49f0-a887-fd84cf577e6b.png">

5. Write Comments
<img width="828" alt="image" src="https://user-images.githubusercontent.com/76721027/198813696-6f6550f0-498b-4663-b10d-b090115868c5.png">

6. Add a review
<img width="788" alt="image" src="https://user-images.githubusercontent.com/76721027/198813718-c2812def-9d27-47d6-96c4-cd26b34bad08.png">

7. Reviewed Items page rendering
<img width="800" alt="image" src="https://user-images.githubusercontent.com/76721027/198813734-b8ec3859-47bd-4719-a900-8be11c091dd9.png">

8. Add item to scrapped items list
<img width="803" alt="image" src="https://user-images.githubusercontent.com/76721027/198813754-dd5367e2-2474-48c9-9473-2edae0247090.png">

9. Scrapped Items page rendering
<img width="806" alt="image" src="https://user-images.githubusercontent.com/76721027/198813767-a8da7f51-2460-40f5-97de-601f1fe79d18.png">

#### API
<img width="1205" alt="image" src="https://user-images.githubusercontent.com/76721027/198813791-6eced497-1b96-423f-abb7-3661f42ebce4.png">


### Implementation Plan
Our implementation plan is to build two pages per sprint. All 3 members of the team participate in programming tasks.
The dependencies between tasks plays an important part in determining the order of development. We will develop ‘Register’ and ‘Login’ page in sprint 3 which create the user and login. Then ‘Main’,’ Item Review’, ‘Scrapped item’ will be developed in order according to their dependencies.

<img width="457" alt="제목 없음" src="https://user-images.githubusercontent.com/61084897/198814479-f97d53f1-6f6f-4c49-9024-8ee0cd7ac605.png">
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-41809ac5-7fff-c1fa-5332-6e0611f35e00"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The division is according to the difficulties of the features. The difficulties of features are expressed as numbers from 1 to 3.</span></p><br /><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Page | Feature | Difficulties(1~3) | Sprints | Challenge
-- | -- | -- | -- | --
Login | Login to Main | 1 | 3 |  
Register | Register and enter the size | 1 | 3 |  
Main | show the recommend pants | 3 | 4 | how to decide recommended items from DB
Main | modal when click pants | 2 | 4 |  
Main | modal when add new review | 3 | 4 | put the review in the right DB
Profile | show the user’s information | 1 | 3-4 |  
Item Review | show reviews of clicked pants | 3 | 5 |  
Item Review | modal when click review | 2 | 5 |  
Scrapped Item | show the item reviews you scrapped | 3 | 5 | gather the reviews in user’s own page
Scrapped Item | show the review you click | 2 | 5 |  

</div><br /></b><!--EndFragment-->
</body>
</html>

### Testing Plan

#### Unit Testing
We will test components and modules by using
-	React-testing-library, Jest, Enzyme for React(frontend)
-	Python unit test for Django(backend).

It is important to find bugs in units early to avoid making the problems bigger and development time longer. We will make the code coverage to least 90%

#### Functional Testing
We will test APIs by also using
-	React-testing-library, Jest, Enzyme for React(frontend)
-	Python unit test for Django(backend).

Also we will make the code coverage to least 90%.

#### Integration Testing
We will use Travis CI for integration testing. It will check that all modules communicate with no problems.


