### Getting started

You can run MateCAT filters either on Unix or Windows.

Ensure to have the latest [Java](http://java.com/) installed on your system.

**Optional**: If you want to handle legacy Microsoft Office formats, PDFs and scanned documents you need also a [MateCAT Win Converter]() instance running and reachable via network.

Download the latest MateCAT Filters release and extract the files somewhere, then run `server` on Unix or `server.bat` in Windows.

*Et voilà*, your instance is up and running!

To test if it works, open your browser and navigate to [http://localhost:8732](http://localhost:8732). You should see a nice interface that make it easy to manually convert files through the service.
You can also call the test endpoint running `$ curl localhost:8732/test` and checking it returns `Server on`.

### Customizing configuration

The default configuration is stored in the `config.properties` file in this repo. 

Copy it in the folder where you extracted the build and customize it. If you launch the run scripts with a `config.properties` in their same folder, the default configuration will be overridden.

### Using the API

Read the [full guide](API-Documentation) in the wiki.