Build Windows Service to listen to the file system changes using .Net Core 3.0

The Setup 
*Important Note : The first thing you need to know is that you need .NET Core 3.0 installed. 

Create Windows Service
1. Firstly we need to publish our application
Run on Developer PoweShell :  ` dotnet publish -r win-x64 -c Release`
2. Create Windows Service using CMD (Run as administrator )  
`sc create WorkerService binpath=C:\Users\jzall\source\repos\WorkerService\bin\Release\netcoreapp3.1\WorkerService.exe`   
The following message should appear `[SC] CreateService SUCCESS`  
3. Commands to see the current state, start and delete the service  :   
 `sc start WindowsService`
`sc stop WindowsService`
`sc delete WindowsService`
`sc query WorkerService`  
It should give the following information :   
`SERVICE_NAME: WorkerService`  
`TYPE               : 10  WIN32_OWN_PROCESS`          
`STATE              : 1  STOPPED`     
  `WIN32_EXIT_CODE    : 1077  (0x435)`      
  `SERVICE_EXIT_CODE  : 0  (0x0)`       
 `CHECKPOINT         : 0x0`        
 `WAIT_HINT          : 0x0`
    
Go check your Windows Services and your service must be listed there .

