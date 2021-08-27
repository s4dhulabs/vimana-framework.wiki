The easiest way is through Docker image build script:
```
sudo git clone https://github.com/s4dhul4bs/vimana-framework.git
cd vimana-framework && sudo ./vmnf_build
```
If the build runs smoothly, you will see the about screen (README image above)

If you prefer you can follow the same steps as the script manually to build the image:
```
timedatectl set-ntp yes
sudo git clone https://github.com/s4dhul4bs/vimana-framework.git
cd vimana-framework
sudo docker build --no-cache=true --network=host -t vimana_framework:alpha .
```
Once the image has been successfully created, you can start Vimana as follows:

```sudo docker run -it --name vimana vimana_framework:alpha about```

And the same image will be displayed.

Of course, the framework can also be executed in the traditional way. directly by code (most stable way so far):
```
sudo git clone https://github.com/s4dhul4bs/vimana-framework.git
cd vimana-framework
pip3 install -r requirements.txt
python3 vimana.py 
```

Example of running a siddhi (vimana module): 

```sudo docker run -it vimana_framework:alpha run --module dmt --target-list 192.168.1.101,192.168.1.212,mypythonapp.com --port-list 5000,5001,8000 --verbose --debug --random --threads 5```


Explaining the command line syntax above:

```run```         Command to run a siddhi (vimana framework module) in inline mode (in this case, module DMT, Django Misconfiguration Tracker)

```--target-list``` The framework supports several types of scope definition arguments (although this also depends on the arguments expected by each module). In this case, a list of IPs and URLs was used with the argument target-list (comma-separated).

```--port-list``` Here, as with the definition of targets, the ports also accept various formats, in this case the port-list with a list of ports to be tested is being used. An important note, when you do not want the defined port to be tested before the chosen module is invoked, the `` --ignore-state`` argument must be passed so that the state of the port will not be checked.

```--verbose```   Enable verbose mode in realtime issues presentation

```--debug```     Enable Vimana debug mode,showing realtime technical information about execution 

```--random```    Enable randomize, this flag, enable randomization in supported modules (for example user-agent, cookies, tokens, etc) 

```--threads```   Configures the number of threads to be executed by the modules involved in the analysis (those that support threads). 

To know the arguments supported by a siddhi, use the syntax: ```vimana.py args --module <module_name>```

*Note: Vimana is a command line tool that does all the representation of the results and interaction through the terminal, so it is important to configure the buffer size to allow the correct presentation. In Terminator this can be done by editing the ```~/.config/terminator/config``` file and adding the following entry below the ```[profile]``` section: ```scrollback_infinite = True```
