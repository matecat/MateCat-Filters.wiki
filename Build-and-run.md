To build this project you need Maven.

First ensure to have the Okapi code installed in your local Maven repository.

	$ git clone https://bitbucket.org/okapiframework/okapi.git
	$ cd okapi/
	$ mvn clean compile install

**Optional**: in *pom.xml* you can find the exact Okapi commit we are using in our production builds. If you want to use it, checkout before installing Okapi in Maven.

Then:

	$ git clone git@github.com:matecat/MateCat-Filters.git
	$ cd MateCat-Filters/
	$ mvn clean compile package

Give a look to the default configuration in the `config.properties` file and adapt it to your needs.

**Optional**: you need the [MateCAT Win Converter](https://github.com/matecat/MateCat-Win-Converter) to handle legacy Microsoft Office formats, PDFs and scanned documents. In the configuration file you can specify the location of the running instance or disable it.

While the MateCat Filters server is running navigate with your browser to [http://localhost:8732](http://localhost:8732) (match the port number with the one in `config.properties`) to use a handy interface to manually convert files.