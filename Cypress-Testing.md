_Note: Updated May 2021_  

Currently, we run our tests using Cypress, a JavaScript end-to-end testing framework.  
Here is the link to the essential methods and code examples:  
[https://docs.cypress.io/api/table-of-contents](https://docs.cypress.io/api/table-of-contents)

# Table of Contents
* Run Tests
* Testing File Structure
* Front End
* Back End

## Run Tests
1. Navigate to the "client" directory and run `npm start`
2. Navigate to the "server" directory and run `node app.js`
3. ssh into the ALL server (involves port-forwarding)
4. Navigate to the root directory (where the "client", "server", and "cypress" directories are on the same level) and run `npm test`. The Cypress UI will open.
5. Click on any test you wish to run. 

## Testing File Structure
.  
+-- .github  
+-- client  
+-- _**cypress**_  
> +-- fixtures  
> > data.json ## mock data here ##
>  
> +-- integration  
> > _test files here_  
>
> +-- plugins  
> > +-- index.js ## reusable functions here ##  
> +-- support  
> > +-- commands.js ## reusable functions here ##  
> +-- videos  
>  
+-- Documentation  
+-- node_modules  
+-- server  
+-- .gitignore
+-- CONTRIBUTING.md  
+-- _**cypress.json**_ ## environment variables here ##  
+-- LICENSE  
+-- package-lock.json  
+-- package.json  
+-- README.md  

### TL;DR
* Write all test files that you intend to directly run in the `integration` directory
* Place all environment variables in `cypress.json`
* Place all mock data in `fixtures/data.json`
* All reusable code / functions go in either `support/commands.js` or `plugins/index.js` (this will help a lot!)
* The "integrations/examples" directory came from the initial installation of Cypress. There is no need to change these files; they are used solely for inspiration.
***


## Frontend Tests
Lorem ipsum
### Create a New Frontend Test
Lorem ipsum

## Backend Tests
Lorem ipsum
### Create a New Backend Test
Lorem ipsum
