# client

## Steps to set up the client-side of the CRUD MERN JS project.

 Make sure you have Node.js and npm installed on your machine before proceeding.

 Open your terminal and navigate to the root directory of your project. Then, run the following command to create a new React application for the client-side:

<!-- ```bash
 npx create-react-app client
``` -->
> npm init vite
![alt text](react.png)

 Navigate to the client directory in your terminal and run the following command to install the necessary dependencies:


## 1. Install dependencies

> npm install bootstrap axios react-router-dom

remove index.css
and it's import in the main.jsx file

clean up the App.jsx file by removing the default content and replacing it with a basic structure for your application.

delete everything inside App.css

in App.jsx,

import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import 'bootstrap/dist/css/bootstrap.min.css';

inside the return 

```jsx
<BrowserRouter>
  <Routes>
    <Route path="/" element={<Home />} />
    <Route path="/create" element={<Create />} />
    <Route path="/update" element={<Edit />} />
  </Routes>
</BrowserRouter>
```
in src directory,
CREATE files (components)
- Users.jsx
- CreateUser.jsx
- UpdateUser.jsx

> have extension installed in your code editor for React components to easily create the boilerplate code.

>ES7+ React/Redux/React-Native snippets | 
dsznajder
17,212,561
(84)
Extensions for React, React-Native and Redux in JS/TS with ES7+ syntax. Customizable. Built-in integration with prettier.

![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-3.png)

## bootstrap
![alt text](image-4.png)

![alt text](image-5.png)

![alt text](image-6.png)

![alt text](image-7.png)

![alt text](image-8.png)

write return keyword
![alt text](image-9.png)

![alt text](image-10.png)

/create
![alt text](image-11.png)

![alt text](image-12.png)

![alt text](image-13.png)

code of html
![alt text](image-14.png)
![alt text](image-15.png)

![alt text](image-16.png)

copy from create and paste in update
![alt text](image-17.png)

![alt text](image-18.png)
![alt text](image-19.png)

<!-- 14:44 is front-end code -->

# Server
![alt text](image-20.png)

![alt text](image-21.png)

![alt text](image-22.png)

express mongoose cors nodemon
![alt text](image-23.png)

![alt text](image-24.png)

![alt text](image-25.png)

![alt text](image-26.png)

![alt text](image-27.png)

![alt text](image-28.png)

## LET'S CREATE CONNECTION TO MONGODB
![alt text](image-29.png)

community server
[ compass GUI - MONGODB ATLASS ]
![alt text](image-30.png)

![alt text](image-31.png)

COPY CONNECTION STRING
![alt text](image-32.png)

![alt text](image-33.png)

DB NAME
![alt text](image-34.png)

## create user model
now create model for user (mongoose schema)
![alt text](image-35.png)

![alt text](image-37.png)

![alt text](image-38.png)

![alt text](image-39.png)

![alt text](image-40.png)

![alt text](image-41.png)

![alt text](image-42.png)

react: npm run dev
![alt text](image-43.png)

![alt text](image-44.png)

when submit clicked
![alt text](image-45.png)

record in db
![alt text](image-46.png)

![alt text](image-47.png)

## navigate 
![alt text](image-48.png)

test navigate
![alt text](image-49.png)

fetch and display actual data
![alt text](image-50.png)

![alt text](image-51.png)

![alt text](image-52.png)

lets write api for fetching all users
![alt text](image-53.png)

![alt text](image-54.png)

![alt text](image-55.png)

<!-- 35:00 -->

## update user

![alt text](image-56.png)

![alt text](image-57.png)

### useParams

![alt text](image-58.png)

![alt text](image-59.png)

![alt text](image-60.png)

getUser
![alt text](image-61.png)

![alt text](image-62.png)

![alt text](image-63.png)

![alt text](image-64.png)

useState not imported
![alt text](image-65.png)

![alt text](image-66.png)

axios error
![alt text](image-67.png)

![alt text](image-68.png)

add /
![alt text](image-69.png)

![alt text](image-70.png)

![alt text](image-71.png)

error is
![alt text](image-72.png)
add underscore
![alt text](image-73.png)

![alt text](image-74.png)

![alt text](image-75.png)

![alt text](image-77.png)

![alt text](image-76.png)

![alt text](image-78.png)

![alt text](image-79.png)

<!-- 45:40 -->

copy onChange
![alt text](image-80.png)

![alt text](image-81.png)

till here reading in update is DONE

form onSubmit and function
![alt text](image-82.png)

![alt text](image-83.png)

![alt text](image-84.png)

<!-- 50:10 update completed -->

delete user 

![alt text](image-85.png)

![alt text](image-86.png)

![alt text](image-87.png)

![alt text](image-88.png)

![alt text](image-89.png)

![alt text](image-90.png)

![alt text](image-91.png)

