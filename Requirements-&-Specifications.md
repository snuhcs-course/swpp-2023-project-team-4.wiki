# Document Revision History
v1.0 - 2023.10.08 Initial version

# Project Abstract
&nbsp; EmoStocks is a supplementary mobile application designed to assist stock traders in making healthier, emotion-free investment decisions. Recognizing that maintaining records is essential for improving trading profitability, the app encourages users to reflect on their past trades, facilitating opportunities for feedback that can enhance future trading success. Users prone to emotional trading tendencies stand to benefit significantly from this app. EmoStocks starts by analyzing users' investment preferences through a brief initial survey, establishing default settings accordingly. Subsequently, users can record their trades twice daily, before market open and after market close. Users are encouraged to faithfully document their emotions, moods, and trade details each day. EmoStocks leverages this emotional data to generate weekly and monthly reports, providing users with valuable insights akin to a trading diary. Users can comfortably utilize EmoStocks for day-to-day trading while also receiving regular analytical reports to aid them in achieving successful trades based on their emotional history. Ultimately, EmoStocks aims to empower traders to make rational, data-driven decisions and cultivate a healthier approach to stock trading, free from emotional biases.

# Customer
&nbsp; EmoStocks is targeting customers in the age range of 20 to 40 who are enthusiastic about stock trading, including students and working professionals. Specifically, our app is designed to cater to users who frequently engage in trading but experience significant fluctuations in their profitability, those who enjoy trading but do not maintain records or provide feedback on their past trades, and users who tend to trade emotionally and impulsively. These user segments are our primary focus for EmoStocks.

# Competitive Landscape
<html xmlns="http://www.w3.org/TR/REC-html40" xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:v="urn:schemas-microsoft-com:vml" xmlns:w="urn:schemas-microsoft-com:office:word"><head><!--[if !mso]>
<style>
v\:* {behavior:url(#default#vml);}
o\:* {behavior:url(#default#vml);}
w\:* {behavior:url(#default#vml);}
.shape {behavior:url(#default#vml);}
</style>
<![endif]

{mso-style-name:"바탕글";line-height:160%;margin-left:0pt;margin-right:0pt;text-indent:0pt;margin-top:0pt;margin-bottom:0pt;text-align:justify;word-break:break-hangul;layout-grid-mode:both;vertical-align:baseline;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt;mso-ascii-font-family:함초롬바탕;mso-ascii-font-family:함초롬바탕;mso-font-width:100%;letter-spacing:0pt;mso-text-raise:0pt;font-size:10.0pt;color:#000000;mso-font-kerning:0pt;}
--></style></head><body><!--StartFragment-->

  | MyStock 주식매매일지 | 주식 다이어리: 주다 | Emostocks
-- | -- | -- | --
1일 매매일지 작성 | O | O | O
Calendar을 통해 기록 확인 | X | O | O
입력한 종목 리스트업 | O | O | O
주간, 월간 리포트분석 | X | X | O
메모에 감정기록란 존재 유무 | X | X | O

<!--EndFragment--></body></html>

# Functional Requirements
Functional requirements focus on what our application is supposed to do. The mandatory features in our product are included.

## Use Cases

## User Stories
<html xmlns="http://www.w3.org/TR/REC-html40" xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:v="urn:schemas-microsoft-com:vml" xmlns:w="urn:schemas-microsoft-com:office:word"><head><!--[if !mso]>
<style>
v\:* {behavior:url(#default#vml);}
o\:* {behavior:url(#default#vml);}
w\:* {behavior:url(#default#vml);}
.shape {behavior:url(#default#vml);}
</style>
<![endif]

{mso-style-name:"바탕글";line-height:160%;margin-left:0pt;margin-right:0pt;text-indent:0pt;margin-top:0pt;margin-bottom:0pt;text-align:justify;word-break:break-hangul;layout-grid-mode:both;vertical-align:baseline;mso-pagination:none;text-autospace:none;mso-padding-alt:0pt 0pt 0pt 0pt;mso-ascii-font-family:함초롬바탕;mso-ascii-font-family:함초롬바탕;mso-font-width:100%;letter-spacing:0pt;mso-text-raise:0pt;font-size:10.0pt;color:#000000;mso-font-kerning:0pt;}
--></style></head><body><!--StartFragment-->

Actor | Park Jihun
-- | --
Goal | Jihun wants to sign up.
Precondition | Jihun is at the log in screen, and he doesn’t have an account.
Success end | Account is created.
Failure end | Account is not created.
Trigger | Jihun presses “Sign Up” button.
Main success scenario | 1. Jihun presses “Sign Up” button. <br> 2. The system shows registration options, and Jihun presses “Get started with Google account” button.  <br> 3. The system shows Google log in page and Jihun signs in with his Google account.  <br> 4. The system shows information input screen.  <br> 5. Jihun fills out all the required fields.  <br> 6. The system activates “Get started” button.  <br> 7. Jihun presses “Get started” button.  <br> 8. Account is successfully created and Jihun is redirected to Main Page.
Extensions | 1. Fail to sign in with Google account. <br> &nbsp; 1) The system notifies Jihun that the Google account ID or password is incorrect, and then returns him to sign in page.  <br> 2. Already registered with the Google account that Jihun logged in with. <br> &nbsp; 1) The system shows a pop-up to inform Jihun that he is already registered with the Google account and asks him if he wants to log in with the account.  <br> &nbsp; 2) If Jihun selects “Yes,” the system logs him in with the account. <br>  &nbsp; 3) If Jihun selects “No”, the system returns him to the Google account sign in page. <br> 3. Jihun does not fill out all the required fields. <br> &nbsp; 1) The system does not activate the “Get started” button, notifying Jihun that all required fields have not been filled out.

</div></b><!--EndFragment-->
</body>
</html>

# Non-functional Requirements

- Performance Requirements:
    - Response Time: The application should respond to user inputs and requests within 2 seconds to maintain a seamless user experience.
    - Load Time: The initial loading time of the application should not exceed 5 seconds on standard broadband connections.
- Scalability:
    - The system should be able to support up to 10,000 concurrent users without performance degradation, considering potential growth in the user base.
- Availability & Reliability:
    - The application should have an uptime of 95%, ensuring that services are accessible to users the majority of the time.
- Data Integrity: 
    - The system must ensure the accuracy and consistency of data at all times, implementing validation checks and constraints to prevent data corruption.


# User Interface Requirements

![UI - iter1 documentation](https://github.com/snuhcs-course/swpp-2023-project-team-4/assets/55523393/1fa13966-42d3-44e6-bdb0-85ce39d7fb1f)

