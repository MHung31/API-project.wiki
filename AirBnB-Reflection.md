This project was part of AppAcademy-Mod 4 Back End Engineering. This Wiki was generated to reflect on the project upon completion. The scope was to create the back end server for a AirBnB similar endpoints.

- Was there something that you really struggled with and had to come up with a creative solution for?
   - Per the API docs, specific json responses (key names and value formats) were required that required manipulating the return responses from the database. I was able to destructure the response from the database output to make it very dry. 

- Is there any code logic or syntax that you're proud of? Is there any code that works, but you think could use improvement? Explain why.
   - I was able to set up images table using polymorphism and the imageableType and imageableId so Spots and Reviews could utilize one table. 
For booking a spot I had to separately create scenarios to prevent booking where there were conflicts for start date, end date, and booking in between dates. I think it was lengthy and could be cleaner.

* Is there any section of code that you think is particularly clean/maintainable?
   - The validation of inputs for create routes I thought was clean as they were reusable to multiple routes and easy to update and maintain. 

* Was there anything you did to make the code DRYer?
   - I used destructuring as much as I could to make the code dry. But there could be improvements, namely Authorization where verifying logged in user is the same as what the user is attempting to update is the same person. That could be made into middleware.
* What did you struggle with most during the project (time management, querying, etc.)? What lessons will you carry with you to your next project to reduce that struggle?
   - I struggled with the querying where it had to include other models. I was unsure if the requirements in the other model, if they were not met, would it return nothing, or an empty search. Turns out if you included "where" with your additional models, it's possible it would return undefined even though the top level model had results. (ex Return a review that exists but no images as part of the review. This scenario if you had a "where" in images, it would return no reviews)
* What did you learn about yourself as a solo programmer?
   - That I enjoy figuring out why things work or don't work and experimenting with the code to understand its limitations
* Were there any tools that you used improve your workflow?
   - DBdiagram was helpful in creating a visual on the relationship between Tables. 
* Is there something you would have done differently if you were to do it over again?
   - There are opportunities to create more middleware or shared functions to make the code dryer.
* Is there something you would like to have done but didn't have the time to do? How would you have approached that feature or task?
   - I would have liked to have used all the destructuring I learned by the end and applied it to the rest of the code. There are various code blocks that accomplish the same thing but coded in different ways as I was trying various methods.
* Was there a moment that you wanted to give up, but you pushed through? How did you keep yourself going?
   - It was difficult figuring out why at times my queries didn't return anything, but I knew I had entered items into the database. It was a lot of trouble shooting and console logging at various steps to see exactly what the issue was but the curiosity of why it was not working pushed me to get through the issue.
* Is there something that you're excited about working on more in the future?
   - I'm excited to redo similar projects to see how much dryer I can get the code to be. I learned a lot through the project and by the end I was getting faster and more efficient. Looking at the code currently, you can see the progression of non-dry code to more calculated code and strategies of implementing routes over time. 
* What did you learn about backend development?
   - There are a lot of scenarios to account for in terms of user inputs so ensuring all various scenarios gave proper error messages to help the user know what they did wrong was interesting.
* What parts of backend development are a good fit with your interests and goals? What parts are not?
   - I enjoy the aspect of retrieving the data and formatting it into a usable way based on what the API docs requested. The security and encryption part were not as interesting to me as they seemed to be pretty much template code and not creative.
* If you were given a similar project to do now, do you think you could do it independently without an instructor? If not, how can you approach the next project with that in mind as one of your project completion goals?
   - I think I could do the project independently, though the set up and authenticate me set up I would definitely still need the basic instructions to ensure they were set up correctly. 
* What other features can you add to your project?
   - Adding multiple users to a booking for tracking
   - Adding ordering of spots by stars or number of reviews
   - Add helpfulness of reviews 
   - Add likes on images
* Is there any advice you could give to another developer looking to do the same thing as you?
   - Read the end point requirements of each item in the API docs carefully. Account for success and error scenarios. Ensure you're accounting for authorization or authentication. 