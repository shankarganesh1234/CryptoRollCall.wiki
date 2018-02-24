### How to install and run locally
* Clone repo
* Install Node and NPM : https://nodejs.org/en/
* Install angular CLI : https://www.npmjs.com/package/@angular/cli
* Run npm install. In case of errors like "integrity checksum failure" -
  
  npm cache --force clean
  
  npm install --update-binary --no-shrinkwrap
* Run angular build - ng b
* Start lite server - ng s --proxy-config proxy.config.json

For production build, use : ng build --prod --aot=false

The application should be accessible at http://localhost:4200