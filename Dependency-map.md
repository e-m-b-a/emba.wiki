<img width="1247" height="982" alt="image" src="https://github.com/user-attachments/assets/88ea57c9-76d0-4d52-8cfc-7fd8255b3efb" />

<img width="1916" height="927" alt="image" src="https://github.com/user-attachments/assets/73ec2914-361c-4fb3-a765-2d84f90fd2aa" />

With a helper function it is also possible to run it standalone after the firmware analysis or directly on an extracted firmware image:

On finished EMBA scan:
```
└─$ ./helpers/firmware_map_builder.sh -e <EMBA log directory>  
```
On plain firmware directory:
```
└─$ ./helpers/firmware_map_builder.sh -f <firmware directory> -l <log directory>
```