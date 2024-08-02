# Welcome to the Digital-Twin-of-Ship-Hull-Corrosion wiki!

The Digital Twin of a Ship Hull for Illustrating Biofouling Dynamics project aims to develop a predictive maintenance system for ships, reducing downtime at ports for maintenance. This system is part of a larger initiative to use underwater drones to capture images, interpolate them on a ship model, and mitigate biofouling.

**Model Importation:** The ship hull model was imported using the GLTF loader.
The model was made permanent to avoid importing different models each time.

**Mesh Hierarchy:** A 'Mesh Hierarchy' button was added to display the hierarchy of the model's mesh components.
Light and Scene Properties: Implemented functionality to alter light type and intensity.
Added an option to view the wireframe of the entire model.

**Mesh Properties:** Upon clicking a particular component of the model, the 'Mesh Properties' button gets activated. Users can change the color of the selected component and view its wireframe.Detailed information about the component, such as the number of edges, vertices, and triangles, is displayed.

**Progressive Corrosion Display:** Introduced a button to show progressive corrosion.When clicked, this feature updates images on the hull every 10 seconds to illustrate progressive corrosion. Logs of the date, time, and name of each image are displayed.

**Hotspots:** Added hotspots to the model.Clicking on a hotspot displays its description along with values of resistance and corrosion.
These values are read from a CSV file using APIs.


## Clone the repository
_' git clone https://github.com/vaishnavickjnvbgk/Digital-Twin-of-Ship-Hull-Corrosion.git '_

## Setup development environment
### VSCode
To begin, we should ensure that we've set up an IDE (Integrated Development Environment) to develop with. If you don't have VSCode already installed, then you can install it from - [VScode](https://code.visualstudio.com./)
NodeJS
We also need Node.js, which includes NPM, since we will be using the npm and npx commands. To check if Node.js is already installed, open a cmd/terminal/shell prompt and type,
node -v You should get a response indicating a version number For example
v18.14.0 Your version should be equal to or higher than v18.0.0.
We can also check the version of NPM, npm -v You want to see no error, but instead a version number equal to, or higher than v8.0.0.


## Dependencies
To set up your development environment, you need to perform these one-time installations to ensure the application runs seamlessly.

**React and React DOM:**
_‘ npm install react react-dom ’_

**React Three Fiber (React bindings for Three.js):**
_‘ npm install @react-three/fiber ’_

**Drei (a collection of helpers for React Three Fiber):**
_‘ npm install @react-three/drei ’_

**Three.js:**
_‘ npm install three ’_

**Three.js examples (for GLTFLoader and postprocessing passes):**
_‘ npm install three-stdlib ’_

**CSS loader (for importing CSS files in JavaScript):**
_‘ npm install style-loader css-loader ’_

**Optional but recommended: create-react-app (to set up a new React project easily):**
_‘ npm install -g create-react-app ’_

***

**React: Ensure you have React installed.**

@react-three/fiber: This is the React renderer for Three.js.
@react-three/drei: This contains useful helpers for working with react-three-fiber.
@react-spring/three: This is used for animations and transitions in Three.js.

**React:**
_‘ npm install react react-dom ’_

**@react-three/fiber**
_‘ npm install @react-three/fiber ’_

**@react-three/drei:**
_‘ npm install @react-three/drei ’_

**@react-spring/three:**
_‘ npm install @react-spring/three ’_


***

**Express: Required to fetch data from the csv file using API’s.**

Path: A Node.js core module for working with file and directory paths.
FS: A Node.js core module for interacting with the file system.
FileURLToPath: A Node.js core utility for working with file URLs.
Papaparse: A powerful CSV library for parsing CSV files.
Cors: A Node.js package for providing a Connect/Express middleware that can be used to enable CORS with various options.

**Express:**
_‘ npm install express ’_

**Papaparse:**
_‘ npm install papaparse ’_

**Cors:**
_‘ npm install cors ’_

After running the above command, the Express server is ready to run with the provided code. 

## Run the app
Once you have set up the development environment, Open the project on VSCode, ensure you are in the ‘[Digital-Twin-of-Ship-Hull-Corrosion](https://github.com/vaishnavickjnvbgk/Digital-Twin-of-Ship-Hull-Corrosion)’ folder.

To start the Express server for data streaming, Open a separate terminal in the directory of server.js  run:
_‘node server.js’_

**DO NOT CLOSE THIS TERMINAL TILL THE END OF YOUR SESSION.**
[Data values are read for hotspots using this.]

Open a new terminal within VScode and install all dependencies using
_‘ npm install ’_

To run the application with local development server:
_‘ npm run dev ’_

To start the Express server for data streaming, Open a separate terminal in the directory of server.js  run:
_‘ node server.js ’_


# Preview 
Play around and interact with the app:
https://digital-twin-of-ship-hull-corrosion.vercel.app/




### Thank You!