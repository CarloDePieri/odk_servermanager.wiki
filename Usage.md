Here you can find detailed instructions on how to create and maintain an ODKSM server instance.

First of all you need to ensure the tool is correctly [installed](https://github.com/CarloDePieri/odk_servermanager/wiki/Installation).

## Create a server instance
To create your first instance you will need to fill in a copy of the config file `config.ini` that can be found
in the root directory of this tool.

The default `config.ini` contains detailed descriptions of every possible option that can be passed to the tool. 

Options from the `config` and `bat` sections will be used to fill in templates for the serverConfig.cfg (the file 
that will be passed with the -config flag to the server) and run_server.bat (the bat that will be used to launch 
the instance).

Options from the `ODKSM` section will be used directly in the tool to set paths, mods and keys, amongst other things. 
Particularly you can specify user mods via a list in the config or passing the path of a mods preset file shared by the 
Arma 3 Launcher. 

Once your config is in order, you may simply drag&drop your config file, e.g. `your_config.ini`, on the `ODKSM.bat` 
to launch the tool.

Alternatively, in the shell:
```
$ ODKSM.bat your_config.ini
```

To launch the instance then simply run:
```
$ run_server.bat
```

## Update a server instance
You can update a server instance if you want to change mission, mods or just a field somewhere. Simply update your 
`config.ini` and relaunch `ODKSM.bat` via drag&drop or shell.

This will re-link / re-copy mods, reset keys and re-compile config files.

Keep in mind that when updating mods in the Arma 3 `!Workshop` folder the keys files will probably change. Sadly there's
 no way to magically link them in the instance, since the name of the file itself changes. This means that after updating 
 the mods you probably will need to update your server instance with ODKSM to re-link keys files.


## More customization
If you find yourself repeating some task specific to a certain addons or config edit, chances are that you may find useful
tips in our [Advanced Usage](https://github.com/CarloDePieri/odk_servermanager/wiki/Advanced_Usage) page.
