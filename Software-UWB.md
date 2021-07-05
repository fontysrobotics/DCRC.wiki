The UWB tags and anchors are very user friendly, they do not require a whole lot of extra code and the setup is not hard either. The only problem is that without knowing where to search, you might be searching for hours before finding an answer, that is why the team has put extra effort in explaining how the code works and how to set up the tags and anchors.

Right now the focus will be on the code to get the position of the tags, in [How to use UWB](https://github.com/fontysrobotics/DCRC/wiki/How-to-use-UWB) more information will be given about how to set up new tags and anchors.

# Setup of the code
To use the UWB tags a few lines of code will be needed to get the communication started, this code uses the "Serial" library in python to get the communication with the tags.

This piece of the code consists of setting up the communication speed, bytesize and some other communication rules. The code that should run once for every tag as a setup is seen below. **The Serial ID for the tag will be unique for every tag and the code will not run if that specific tag is not connected**.

To get the Serial ID on the Raspberry Pi, go to the "/dev/serial/by-id" folder, in there a file will appear for every tag connected, to check which tag has which ID, just disconnect one and the file with its ID will disappear and leave you with only the one still connected, after that you can connect the other tag again and check that tag's ID.

```
SerialComm = serial.Serial()  
SerialComm .port = '/dev/serial/by-id/usb-SEGGER_J-Link_000760115163-if00' #Serial ID for the used tag  
SerialComm .baudrate = 115200
SerialComm .bytesize = serial.EIGHTBITS 
SerialComm .parity =serial.PARITY_NONE 
SerialComm .stopbits = serial.STOPBITS_ONE 
SerialComm .timeout = 1
SerialComm .open()
SerialComm .write(b'\r\r')
```

After this, the communication should be closed and opened again to get the communication fully functional.

```
time.sleep(1)
SerialComm .close()
time.sleep(0.5)
SerialComm .open()
```

# Data reading
Now you are ready to get the position from the tags that are hooked up to the Raspberry Pi.
To do this, this piece of code should be used. It writes some data on the Serial line and after that reads that data and convert it to a string which will be used later to get the X, Y and Z positions of the tag

```
SerialComm .write(b'apg\n')
SerialComm .readline()
data= str(SerialComm .readline())
```

Now, "data" will contain a string with the position of the tag, the only problem left; it's a string and not the separated X, Y and Z values we want. To resolve this problem, the following piece of code can be used.

This piece of code will split the string into multiple values and store that in a list with the same name. The place where the string is split into multiple values is at the spaces, the original message will look something like "x:2.0 y:3.0 z:1.0 qf:0.0\\r\\n", after this string is split at its spaces a list like this will come out: data["","x:2.0","y:3.0","z:1.0","qf:0.0\\r\\n"]. 

But to use these values we only want the actual values and not the "x:" and such in front, to solve this we take those letters and replace them with nothing, and convert the leftover values to floats. This makes the list look something like: data["",2.0,3.0,2.0,"0.0\\r\\n"], This already looks a lot more like a useable list. The last thing that should be done is to remove the first empty string and the letters at the last string, this results in the list looking like: data[2.0,3.0,1.0,0.0].

This data can then be used by other functions to make calculations or visualize where the tag is located.

```
data= data.split(' ')
data[1] = float(data[1].replace("x:","")) 
data[2] = float(data[2].replace("y:","")) 
data[3] = float(data[3].replace("z:","")) 
data[4] = data[4].replace("qf:","")
data[4] = float(data[4].replace("\\r\\n'",""))
data.pop(0)
```

Those pieces of code are all that needs to be done to get the location of a UWB tag connected to a Raspberry Pi, in this project two tags will be used, a front and a rear tag, an example for that code is shown below.

```
### setup ###
#Rear tag serial config
serRear = serial.Serial()
serRear.port = '/dev/serial/by-id/usb-SEGGER_J-Link_000760115163-if00' #Serial ID for the used tag  
serRear.baudrate = 115200
serRear.bytesize = serial.EIGHTBITS 
serRear.parity =serial.PARITY_NONE 
serRear.stopbits = serial.STOPBITS_ONE 
serRear.timeout = 1
serRear.open()
serRear.write(b'\r\r')

#Front tag serial config
serFront = serial.Serial()
serFront.port = '/dev/serial/by-id/usb-SEGGER_J-Link_000760116036-if00' #Serial ID for the used tag  
serFront.baudrate = 115200
serFront.bytesize = serial.EIGHTBITS 
serFront.parity =serial.PARITY_NONE 
serFront.stopbits = serial.STOPBITS_ONE 
serFront.timeout = 1
serFront.open()
serFront.write(b'\r\r')

time.sleep(1)

serFront.close()
serRear.close()

time.sleep(0.5)

serFront.open()
serRear.open()

### location reading ###
# read location data from rear UWB tag
serRear.write(b'apg\n')
serRear.readline()
dataRear= str(serRear.readline())

# read location data from front UWB tag
serFront.write(b'apg\n')
serFront.readline()
dataFront = str(serFront.readline())
print(dataFront)

# extract x, y, z and qf values from the raw received data of the rear tag
dataRear = dataRear.split(' ')
dataRear[1] = float(dataRear[1].replace("x:","")) 
dataRear[2] = float(dataRear[2].replace("y:","")) 
dataRear[3] = float(dataRear[3].replace("z:","")) 
dataRear[4] = dataRear[4].replace("qf:","")
dataRear[4] = float(dataRear[4].replace("\\r\\n'",""))
dataRear.pop(0)

# extract x, y, z and qf values from the raw received data of the front tag
dataFront = dataFront.split(' ')
dataFront[1] = float(dataFront[1].replace("x:","")) 
dataFront[2] = float(dataFront[2].replace("y:","")) 
dataFront[3] = float(dataFront[3].replace("z:","")) 
dataFront[4] = dataFront[4].replace("qf:","")
dataFront[4] = float(dataFront[4].replace("\\r\\n'",""))
dataFront.pop(0)
```
