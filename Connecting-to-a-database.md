Now to get started with Schematic, it needs to know how to connect to your database, currently to do this you need to first setup your folders for your schematic configuration.

First thing, in the root of your project create a folder for your schemas

		$ mkdir schemas

Within the folder you have just created now create a config folder:

		$ cd schemas/
		$ mkdir config

Once this is done you can create the config files for your environment, Schematic is designed to be multi-environment, what this means in Schematics point of view is that it allows you do define and pick and choose which details you want to use for connecting.

You define environments in config files for example create a localhost environment

		$ touch localhost.yaml
		
Your configs must be in the format of the rest of your schema files.

		$ nano localhost.yaml

Now open up your config file and paste the following:

		host: 127.0.0.1
		user: root
		pass: 123		

Ensure that this is formatted correctly if you're using YAML, and format accordingly if you're using JSON, setup your database user for schematic and put it in the place of the user and password above.

Now that you've done that you will can create a config file which will have information about the file format to use for your schemas and configurations and also the directory your schemas live in, if you don't create this configuration file then you'll need to pass it through in the commands.

		$ touch .schematic.yaml

Within the configuration file add a directory line configuration to define the directory for your schemas:

		$ nano .schematic.yaml

		directory: /Users/andrefigueira/Projects/Schematic/schemas/

You would follow these steps for each environment you want Schematic to connect to, currently Schematic does not support SSH tunneling to be run locally on remote machines to which you need a tunnel to.