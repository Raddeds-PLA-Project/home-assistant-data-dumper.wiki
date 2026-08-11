# API

This is used for development purposes.

## Frontend pages
- `/` / `/index.html`
    - Routes to the main status page of the addon.
- `/view`
    - Routes to the data view page of the addon.
- `/about`
    - Routes to the about page of the addon.

## Backend API
- `/api`
    - `/api/worker`
        - `/api/worker/tasks`
            - Lists currently active tasks (JSON).
            ```json
            {
                "status": "WorkerState.RUNNING",
                "tasks": [
                    {
                        "type": "DataCollectionTask",
                        "title": "Logbook API Collection Task",
                        "status": "TaskState.RUNNING",
                        "description": "Determining timerange to log",
                        "error": null
                    }
                ]
            }
            ```
    - `/api/export`
    - `/api/db`