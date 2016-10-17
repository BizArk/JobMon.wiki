An instance in JobMon represents a single execution of a job. Instances are required for logging.

## Instance Schema
* **job:** The `_id` of the job. This field might be replaced with the job document in some calls. *OBJECTID*, *REQUIRED*, *REF=JOB*
* **agent:** The `_id` of the agent that the job is installed on. This field might be replaced with the agent document in some calls. *OBJECTID*, *REQUIRED*, *REF=AGENT*
* **created:** The time the instance was created. *DATE*, *REQUIRED*, *DEFAULT=NOW*
* **started:** The time the running job first acknowledges the instance. *DATE*
* **completed:** The time the instance completed. *DATE*
* **stop:** If set, the instance should stop the next time it checks the API.

## `GET /api/instances`
This will return a list of instances. Can be used with [[query parameters|JobMon-API#queries]].

#### Possible Errors (status 400):
* **QueryError:** Error returned by MongoDB due to a problem with the query.

## `POST /api/instances`
Called by the agent to start the instance. Will return a 400 error if the instance cannot be created. Check the error message to determine the cause.

#### Possible Errors (status 400):
* **AgentDisabled:** The agent has been disabled (`agent.enabled == false`).
* **JobDisabled:** The job has been disabled (`job.status != 'Enabled').
* **MaxInstancesExceeded:** The maximum number of currently running instances has been exceeded (`[num instances] >= job.maxInstances`).

## `GET /api/instances/{instance._id}`
Gets the document for the requested instance. 

## `PATCH /api/instances/{instance._id}`
Updates just the supplied values. The only field that can be updated is the `stop` field.

## `PUT /api/instances/{instance._id}/start`
Must be the first call in the job before any log messages are sent. This acknowledges that the instance has been started.

## `GET /api/instances/{instance._id}/logs`
Gets the log messages associated with the instance. Use `GET /api/messages` for query syntax support.

## `POST /api/instances/{instance._id}/logs`
Adds a log message to the instance. Supported message fields: `logLevel`, `message`, `details`, `source`. Review the [[Message]] topic for more information about these fields.

#### Possible Errors (status 400):
* **InstanceNotStarted:** Unable to log messages before the instance is started.
* **InstanceCompleted:** Unable to log messages after the instance has completed.
* **InvalidLogLevel:** Log levels must be in the enum ['Trace', 'Debug', 'Info', 'Warn', 'Error', 'Fatal']
* **JobNotFound:** The job that the message is being logged to wasn't found.

## `PUT /api/instances/{instance._id}/complete`
Must be the last call in the job after all log messages are sent. This acknowledges that the instance has been completed. The job should ensure this is called, even in the event the job exits due to an unexpected error. In C# or Java, you would wrap your code in a try..finally.

## Instance Workflow
Instances are one of the more complex parts of JobMon. Here is the expected work flow for an instance.

1. The scheduler tells the agent to start the job.
1. The agent checks to see if the most current version of the job is installed.
1. If not installed, the agent uninstalls the old job (if it exists) and then installs the new job.
1. The agent creates a new instance.
1. The agent starts the job, passing in the instance ID.
1. The job calls the server to acknowledge the instance.
1. The job can log messages and get updates about the instance from the server.
1. Once the job is complete, it calls the server to mark the instance as complete.

* If the instance is created but not started, it will go into an error condition (amount of time configured by JobMon).
* If the instance is started but not completed (amount of time configured by the job), it will go into an error condition.
