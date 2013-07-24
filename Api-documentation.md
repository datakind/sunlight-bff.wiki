> [Wiki](Home) ▸ **API Documentation**

## Legislator Events
The Legislator Events tools are a small collection of script that allow users to execute a number of tasks for creating JSON objects containing data about all of the legislative actions taken by a given legislator.  This data is the then consumed by the timeline to visualize these actions.  

Tasks are executed by passing the task name to the run script along with any required flags
```bash
./run TASK_NAME --FLAGS
```

There are three available tasks:
##### List Legislators  
Lists the current legislators available for creating data objects

##### List Events
Lists the events available to include in the legislator objects 

##### Legislator Events
The main task which creates the legislator JSON.  Takes a ```bash 
--legislator="LEGISLATOR_NAME"``` 
flag.  Names.  The legislator name must match the name in the legislators yaml, so if an error is returned use the List Legislators task.   

Additional task can be added by simply by creating new modules in the task folder.  They do, however, need to have a run method to be executable by the run script.  
