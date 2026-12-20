# cs465-fullstack
CS-465 Full Stack Development with MEAN


Architecture

Throughout this project, I worked with both Express HTML and an Angular single-page application (SPA). The Express frontend relied on server-side rendering, whereas Angular allowed for a more dynamic experience without needing to reload the entire page. JavaScript was used throughout the project to implement functionality on both the frontend and backend. I found Angular to be more complex to set up, but it also offered more flexibility.

We used MongoDB because it is a NoSQL database that stores data in a document-based format. This works well with the MEAN stack because data can be easily passed between the different layers of the application without having to work with a traditional relational database structure.

Functionality

JSON is a format for storing and transferring data, whereas JavaScript is a programming language. JSON allows the frontend and backend to communicate with each other by providing a consistent format for exchanging data through API requests.

One example of refactoring during this project was moving from hardcoded trip information to retrieving trip data from the database. Another example was creating reusable Angular components for displaying individual trips. Reusable UI components make the application easier to maintain, reduce redundant code, and help keep the design consistent throughout the application.

Testing

Throughout this project, I worked with several HTTP methods including GET, POST, and PUT. Each method serves a different purpose, such as retrieving, creating, or updating data. Endpoints provide a specific location for the frontend to interact with these backend functions.

Adding security made testing a little more complicated because certain endpoints required authentication. Implementing JWT authentication meant that I had to consider not only whether an endpoint worked, but also whether the user requesting access was authorized to use it.

Reflection

As someone who already works in IT infrastructure, I think this course helped me develop a better understanding of applications from a developer's perspective. I have experience working with the infrastructure that supports applications, but understanding how those applications are actually built is valuable in its own right.

I gained experience working with Angular, Express, MongoDB, REST APIs, and authentication. While I wouldn't consider myself an expert in any of these technologies yet, I feel much more comfortable understanding how the different pieces of a full stack application work together. This will be particularly useful as I continue pursuing a career in infrastructure engineering, DevOps, and eventually architecture.
