https://github.com/CSCI-40500-Fall-2025/project-project-7/blob/d9aa641a639a9eede3936751e84dfa088b4f8397/src/app/usercredentials/signup/inputValidation.tsx


Our website has users inputing two types of information - email and password
-### ## Email (lines 6 - 9):
* Our program checks if the given email matches a standard email format. What that means is that it must contain '@' as well as a valid domain structure. Sometime like fake@gmail.com would work but fakegmail.com or fake@gma1l.com would fail. The library does allow for many characters to be used, such as + or -, but there any given input with two consecutive '.' would fail. 

-### Password (Lines 12 - 29):
* Our program uses the validator library to check the format of the given string. The minimum length of the password is 8, but the maximum length of 14. It must contain a combination of characters where there is at least one lowercase letter, one uppercase letter, one digit, and one special character. If the password does not match these requirements, our website will not allow the user to continue until they enter a valid password

