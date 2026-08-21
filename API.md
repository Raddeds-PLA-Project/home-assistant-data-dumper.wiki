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
            - Equivalent to pressing "Export Data" in the frontend.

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

    - `/api/run`
        - `/api/run/collection`
            - Runs an immediate data collection task.
            - Equivalent to pressing "Run data collection" in the frontend.

    - `/api/versions`
        - Returns application and database versions (JSON):
            ```json
            {
                "app_version": "1",
                "db_version": "1"
            }
            ```
