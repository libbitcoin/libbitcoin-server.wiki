#### Command Line

Libbitcoin Server uses source code generation and Boost's [program_options](http://www.boost.org/doc/libs/1_49_0/doc/html/program_options/overview.html) library to bind command line parameters to strongly-typed internal settings.
```sh
$ bs --help
```
```
Usage: bs [-hisv] [CONFIG]                                               

Info: Runs a full bitcoin node in the global peer-to-peer network.       

Options (named):

-h [--help]          Get list of options for this command.               
-i [--initchain]     Initialize database in the configured directory.    
-s [--settings]      Display the loaded configuration settings.          
-v [--version]       Get version information.                            

Arguments (positional):

CONFIG               The path to the configuration settings file.    
```