**Technical Requirements:**

1. The system shall have user authentication to allow secure logins. 
   - 1.1. Implement user registration with email verification. **Not Completed**
   - 1.2. Provide password reset functionality. **Not Completed**

2. The system shall have a relational database for storing user data, recipes, and ingredients.
   - 2.1. Design and implement a normalized database schema. **Completed** [#8](https://github.com/erhan-yasar/SWE573_v2/issues/8)
   - 2.2. Ensure database scalability for large volumes of data. **Completed** [#8](https://github.com/erhan-yasar/SWE573_v2/issues/8)

3. The system shall have a robust recipe search feature with filters.
   - 3.1. Implement keyword-based recipe search. **Completed** [#12](https://github.com/erhan-yasar/SWE573_v2/issues/12)
   - 3.2. Allow filtering by dietary preferences and ingredients. **Not Completed**
   - 3.3. Provide advanced search options, such as sorting and pagination. **Not Completed**

4. The system shall have an interface for users to add, edit, and manage recipes.
   - 4.1. Create a user-friendly recipe submission form. **Completed** [#9](https://github.com/erhan-yasar/SWE573_v2/issues/9)
   - 4.2. Implement editing and version control for recipes. **Not Completed**
   - 4.3. Allow recipe owners to manage their recipes. **Not Completed**

5. The system shall integrate with a nutrient data source to provide nutrition information for ingredients.
   - 5.1. Integrate with a reliable nutrient database or API. **Completed** [#13](https://github.com/erhan-yasar/SWE573_v2/issues/13)
   - 5.2. Retrieve and display micro and macro nutrient data for each ingredient.(Done for total ingredients) **Partially Completed** [#13](https://github.com/erhan-yasar/SWE573_v2/issues/13)

6. The system shall provide user profiles with options for personalization.
   - 6.1. Allow users to set dietary preferences and restrictions. **Not Completed**
   - 6.2. Provide the option to customize user profiles with avatars and personal information. **Not Completed**

7. The system shall optimize performance for fast loading times.
   - 7.1. Optimize images and assets for quick loading. **Not Completed**
   - 7.2. Implement caching mechanisms to reduce server load. **Not Completed**

8. The system shall allow users to follow other users.
    - 8.1. Implement a "Follow" feature for users to subscribe to recipe creators. **Not Completed**

9. The system shall allow users to comment and ask questions about recipes.
    - 9.1. Implement a comment section for each recipe. **Not Completed**
    - 9.2. Allow users to post questions and receive answers from recipe creators. **Not Completed**

10. The system shall allow users to rate recipes.
    - 10.1. Implement a rating system for users to rate recipes. **Not Completed**
    - 10.2. Display average ratings and user reviews for each recipe. **Not Completed**

11. The system shall allow users to derive their version of the recipe.
    - 11.1. Provide a "Derive" or "Adapt" feature for users to create their variations of existing recipes. **Not Completed**
    - 11.2. Link derived recipes to the original recipe. **Not Completed**

12. The system shall recommend recipes for users.
    - 12.1 Provide a recommended section that includes users` followers higher rated recipes. **Not Completed**

**Non-Technical Requirements:**

1. The system may have an intuitive and user-friendly interface to enhance user experience.
    - 1.1. Design an easy-to-navigate user interface (UI). **Completed** [#11](https://github.com/erhan-yasar/SWE573_v2/issues/11)
    - 1.2. Optimize UX with a clear layout and user guidance. **Completed** [#11](https://github.com/erhan-yasar/SWE573_v2/issues/11)

2. The system may maintain high-quality recipe content, including accuracy and completeness.
    - 2.1. Encourage recipe contributors to provide accurate instructions and ingredient quantities. **Completed** [#11](https://github.com/erhan-yasar/SWE573_v2/issues/11)
 
3. The system can comply with legal requirements, such as copyright and licensing for recipes and nutrient data.
    - 3.1 Ensure recipes and content comply with copyright and licensing regulations. **Not Completed**
    - 3.2 The System shall comply with KVKK. **Not Completed**
