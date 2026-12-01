# Notes

This is a short summary of the process behind writing the documentation for TaskFlow API. This summary describes how I approached the TaskFlow API documentation test, the decisions I made, and what I would do differently.

The first step was getting used to Mintlify's web editor. After creating an account, I created a few test documents and used some of the content templates, then published them to see how they would look.

Then, I moved on to test the actual endpoints. My first instinct was to check GET /projects and see if it returned an empty list. I wrote a simple CURL command with the provided key, which returned 404 Not Found. Although the request failed, the 404 confirmed the server was online, so I proceeded to read the YAML file to check the existing endpoints.

After checking the endpoints, I created a few requests in Postman to use as references later. I proceeded to create a project, then a few tasks inside that project, then updated the task, listed all tasks, and finally, deleted a task. After getting the success responses, I started drafting a quickstart document.

Before uploading the document to Mintlify, I wanted to learn more about the platform, so I checked the documentation and learned that it can generate an API Reference automatically from a YAML file. Before doing that, I decided to connect a GitHub repo rather than use the automatic repo management from the platform. After successfully connecting to GitHub, I uploaded the openapi.yaml and docs.json file and published them. I ran into some errors, which I quickly fixed, then finished the Quickstart draft.

The Quickstart page is meant to show the user how to start using the API with practical examples, but it does not explain the architecture or errors., so I also created Concepts and Troubleshoot to cover those topics.

If I had more time, I would spend it experimenting with visual configurations in Mintlify. I would like to add a proper logo and favicon, create a landing page instead of a Home document and change the color scheme so the site has a proper visual identity.

Finally, if I may add my personal opinions on the API design: it is a very simple API with only 5 endpoints, and it can serve its purpose if it were to be used by a real project. However, I believe it is missing some key features needed for production use. For example, there is no GET or DELETE endpoint for projects. If a user loses a project_id, that project and all its tasks become inaccessible. This is acceptable for a demo, but a production API should address these gaps.
