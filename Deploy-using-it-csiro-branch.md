
Checkout the it-csiro branch  
  - `$ git checkout it-csiro`   

Build the docker image
  - `$ docker build -t ldreg .`   

Run the docker container in privileged mode (not ideal but will refactor later)
  - `$ docker run -d -P --name it-csiro-ldreg --privileged ldreg`   

Also see https://wiki.csiro.au/display/VOCAB/Deploying+a+local+instance+of+LDR+from+scratch 