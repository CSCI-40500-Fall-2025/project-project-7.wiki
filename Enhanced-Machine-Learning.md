# The task that we did
Our group decided to do option 1 where we have to enhance our project to take action on behalf of the user based on the output of our ML component.

# Description of our project's enhanced learning component
Our project uses gemini to first generate a few questions that the user can answer based on the topic that they are learning. Once the user is done with the questions, they will be taken to a review page where all the questions are displayed. It shows the choices the user picked highlighting it if the user got it wrong and green if they got it right. If the user wants to do more practice questions, gemini will be given all the questions that the user got wrong. It will then generate a new set of questions based on those questions to enhance the user's learning experience. If the user did not get any questions wrong but wishes to practice again, gemini will be prompt to generate harder questions to help the user get all the practice they need.

# Description of how the enhancement differs from previous deliverable
Our previous deliverable did not give the user the option to get a new set of questions to practice with. Even though we had a way of keeping track of which questions the user's got wrong, that information was not used to enhance the user's learning in any way. 

# Description of how we integrated the component into our existing application
To integrate the component into our application, we simply added another function that did an api call to gemini to fetch another set of questions based on given user data. Once the questions were received, they would the be displayed for the user to answer.

### Permalink to file where we implemented the enhance machine learning 
https://github.com/CSCI-40500-Fall-2025/project-project-7/blob/30d8d7bd9a40fc5a554b36810f7478d9409a64a8/src/app/courseLesson/questions/review.tsx

## Challenges in integrating the component
One big challenge that we faced was with information being passed around different components. We had a lot of trouble passing data around to ensure the gemini would generate a set of questions that was related to the current topic that the user was on.