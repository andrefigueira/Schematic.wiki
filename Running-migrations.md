To run the migrations you must make sure first you have schema files created.

	$ schematic migrations:execute ~/Projects/Schematic/schemas/ localhost yaml
	
You must specify the directory, the environment and the format of the schema files to use, it's as simple as that, if you have any exceptions this is due to bad configuration of your schemas, and this will tell you where your problem lies! If you have any problems please raise them in the issues area.