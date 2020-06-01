## Technology stack

#### Introduction

__Therapy Manager__ is a web application designed to run locally on a machine. The server-side support states of the data (undo/redo history, table management, etc.) while the client-side support states of the user interface (routing, view pagination, etc.). The client-side makes GET and POST ajax calls to the back-end to modify/fetch data from the server-side. This architecture provides a clear distinction between data and UI.

#### Technologies used

The technology stack used to build web application is [MERN](https://www.educative.io/edpresso/what-is-mern-stack). 
![MERN architecture](https://qph.fs.quoracdn.net/main-qimg-88d2f230f5ed8864e2f31fb5b2ac16d5)

Below are the technologies being used:

1. [MongoDB](https://docs.mongodb.com/): Document database: According to Wikipedia, “MongoDB is a cross-platform document-oriented database program. Classified as a NoSQL database program, MongoDB uses JSON-like documents with the schema. MongoDB is developed by MongoDB Inc.”
    * It is a non-relational database where each record is a document that has key-value pairs similar to JavaScript Object Notation (JSON). 
    * It is schema-less and supports Flexible Document Model. 
    * Data stored in the form of JSON that allows us to use objects, arrays, Strings and its browser compatibility is wide. 
    * Scalability

2. [ExpressJS](https://expressjs.com/): It is a back-end web application framework which is running on top of Node.js. It is easier to write the back-end code utilizing Express. Instead of writing server-side code on Node.js directly, we will use Express to simplify this task. It will help build robust websites and API.
    * It is Asynchronous and Single-threaded
    * Fast & scalable with many features available as plugins
    * Promotes code reusability

3. [React.js](https://reactjs.org/docs/getting-started.html): It is a JavaScript library that will help write a powerful client-side application. It can be used to build single-page web applications and can handle rapidly changing data. The React library will be used for creating front-end views rendered in HTML. It acts as a hook between front and back end in the MERN stack.
    * React.js supports Components. These are building blocks of User-Interface wherein each component with a separate logic (promotes code reusability) and contributed to the overall UI. 
    * React features like Components, Virtual DOM, and JSX contributes to higher performance of the app as compared to other libraries. 

4. [Node.js](https://nodejs.org/en/docs/): JavaScript runtime environment- Node.js allows us to run the code outside the browser on our own server and is designed to build a scalable network application. It works without enclosing HTML page and uses its own module system to put together multiple JS files.
    * It is single-threaded
    * Scalable
    * Faster code execution and is built on Google Chrome’s JS Engine


#### Client to Server

There two separate entities: A client-side (Therapist's browser) and the server-side. Here we will use react, JavaScript, HTML/CSS. The client-side is responsible for presentation/UI and functionalities like updating, validating user input, showing a list of patients, calendar appointments, etc. everything the user sees. The React.js library is used to provide a high-quality user experience. On the server-side, three other technologies: NodeJS, ExpressJS, and MongoDB. The server-side will have all the business logic that is hidden from the user because of the security reasons and not to compromise the efficiency of the browser. The data (patient records, upcoming/past appointments, notes) will be stored. The middleware is supported by ExpressJS and NodeJS. The authentication logic like passwords, logins, the combination of passwords and emails will also be handled on the server-side so that a user cannot directly manipulate our code.

![React server-side rendering](https://cdn-images-1.medium.com/max/1200/1*jhD-rWxuFvo17Q1Mw6LuEw.jpeg)


#### Communication between endpoints

The front and back endpoints are decoupled entities that are going to communicate through requests and responses. From the client-side, we send background requests via JavaScript to the backend and consequently, backend sends a response. This response is then used to update and manipulate the existing web page that the user is seeing. The data here is exchanged in the JSON format. For example, information about a new patient will be sent in JSON format to the backend which in turn will be stored in our database. The endpoints will work together using APIs. An Application Program Interface will be created on the server-side. This API on the back-end will act as a door to the requests from our front-end entity. In other words, front-end is going to interact with back-end logic with the help of APIs.

![Stack Architecture](https://webassets.mongodb.com/_com_assets/cms/MERN_Stack-g2t2atpx2n.png)


#### Libraries used

1. [NPM](https://docs.npmjs.com/)
2. [Mongoose](https://mongoosejs.com/docs/api.html)
3. [BodyParser](https://www.npmjs.com/package/body-parser)
4. [PassportJS](http://www.passportjs.org/docs/)