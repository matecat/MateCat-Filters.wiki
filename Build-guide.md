To build this project you need Maven.

First ensure to have the Okapi code installed in your local Maven repository.

	$ git clone https://bitbucket.org/okapiframework/okapi.git
	$ cd okapi/
	$ mvn clean compile install

**Optional**: in *pom.xml* you can find the exact Okapi commit we are using in our production builds. If you want to use it, checkout before installing Okapi in Maven.

Then:

	$ git clone git@github.com:matecat/MateCAT-filters.git
	$ cd MateCAT-filters/
	$ mvn clean compile package

For the default launch scripts look in the bin folder.