# Folder Structure

Missionfolder
-init.sqf
-tasks
--t1.sqf
....

# init.sqf

TBMod_tasks_Tasks = ["T1","T2", "T3"];

# tasks Template

```
_canInit = {
    true; //Startet sofort
};

_init = {
	
};

_initserver = {

};

_canComplete ={
	!alive badenemy;
};

_complete = {
	
};

_completeServer = {

};

_canFail = {
	false;
};

_failed = {

};

_failedServer = {

};

[_canInit,_init,_initserver,_canComplete,_complete,_completeServer,_canFail,_failed,_failedServer];
```