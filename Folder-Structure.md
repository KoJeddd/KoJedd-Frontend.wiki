# De-Collaborator Folder Structure

We'll only be focusing on the src folder which is the folder that really concerns you guys

* src
  - components
     - Cards
     - Forms 
     - Icons
     - Buttons
     - Pagination
  - data
     - dummyData (to simulate data that will be coming from the backend)
     - images (to store images that will be used)
        - Avatars
        - Brands
  - pages (will be updated after components have been completed)
  - slices (to store redux toolkit slices for state management)
  - styles (using SCSS)
    - componentStyles (Stores styles for individual components
    - generalStyles (Stores general styles like colors and fonts)
    - style.scss (will be compiled to styles.css)
    - tailwind.css (stores tailwind configurations)
  - App.jsx
  - main.jsx (instead of the usual index)
  - store.js (to make our redux toolkit slices to be accessible everywhere in 
    the application )