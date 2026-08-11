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
        - `/api/worker/schedule`
            - Lists scheduled entries currently in the scheduler (JSON).
            - Each entry has the shape:
                ```json
                {
                    "schedule": [
                        {
                            "task": {
                                "type": "TestTask",
                                "title": "example",
                                "status": "TaskState.NOT_STARTED",
                                "description": "",
                                "error": "None"
                            },
                            "queue_time": "2026-01-01T12:00:00",
                            "daily": false
                        }
                    ]
                }
                ```

    - `/api/export`
        - `/api/export/sqlite`
            - Downloads the raw SQLite database file as an attachment named `radded_data_dumper.sqlite3`.

    - `/api/db`
        - `/api/db/info`
            - Returns basic database metadata (JSON). If the DB is locked this will indicate that; otherwise it returns the newest entry time (ISO) and the entry count. Example:
                ```json
                {
                    "is_unlocked": true,
                    "newest_entry_time": "2026-03-01T12:00:00",
                    "oldest_entry_time": "2026-01-01T12:00:00",
                    "entry_count": 123
                }
                ```

    - `/api/versions`
        - Returns application and database versions (JSON):
            ```json
            {
                "app_version": "1",
                "db_version": "1"
            }
            ```

## Test Routes
These routes may be added and removed as development progresses.

- `/task/<data>`
    - App route used for testing: creates a `TestTask` with the provided `<data>` as the title and adds it to the `TaskWorker`. Returns a plain text acknowledgement.

- `/schedule/<time>/<name>`
    - App route used for testing the scheduler: creates a `ScheduleEntry` with `queue_time` parsed via `datetime.fromisoformat(<time>)` and a `TestTask` titled `<name>`, then adds the entry to the `TaskScheduler`. Returns a plain text acknowledgement.

- `/logtest/<timestart>/<timeend>`
    - App route that proxies to the Home Assistant API logbook retrieval via `HomeAssistantAPI.retrieve_log(end_time=<timeend>, start_time=<timestart>)`. Dates are expected in ISO format; returns the JSON logbook returned by Home Assistant.

- `/forcedata`
    - App route that forces an immediate data collection task: enqueues a `DataCollectionTask` (uses the configured `EntityHistoryDatabase` and `HomeAssistantAPI`) on the `TaskWorker`. Returns a plain text acknowledgement.