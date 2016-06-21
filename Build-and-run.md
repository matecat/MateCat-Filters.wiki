To build this project you need Java 8 and Maven.

First ensure to have the Okapi code in the MateCat branch installed in your local Maven repository.

	$ git clone https://bitbucket.org/okapiframework/okapi.git
	$ cd okapi/
	$ git checkout matecat
	$ mvn clean install -DskipTests=true

**Optional**: in *pom.xml* you can find the exact Okapi commit we are using in our production builds. If you want to use it, checkout before installing Okapi in Maven.

Then:

	$ git clone https://github.com/matecat/MateCat-Filters.git
	$ cd MateCat-Filters/
	$ mvn clean package -DskipTests=true

With instructions above you have built the `filters-1.1.4.jar` in the `target` folder.
To run it just type:

	$ cd target
	$ cp ../src/main/resources/config.sample.properties config.properties
	$ java -cp ".:filters-1.1.4.jar" com.matecat.converter.Main

**Note**: You should use ".;filters-1.1.4.jar" (notice the semicolon) if you are on Windows.

Give a look to the default configuration in the `config.properties` file and adapt it to your needs.

**Optional**: you need the [MateCat Win Converter](https://github.com/matecat/MateCat-Win-Converter) to handle legacy Microsoft Office formats, PDFs and scanned documents. In the configuration file you can specify the location of the running instance or disable it.

While the MateCat Filters server is running navigate with your browser to [http://localhost:8732](http://localhost:8732) (match the port number with the one in `config.properties`) to use a handy interface to manually convert files.