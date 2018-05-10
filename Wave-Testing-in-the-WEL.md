
# CPU 100% power even when idle

Happens in Real-Time synch when Simulink crashes.

IDLEDISABLE prevents the CPU from throttling itself, causing heat and the fan noise I observed. Additionally, this manifested in the Task Manager as "100% CPU usage".

`PowerCfg /SETACVALUEINDEX SCHEME_CURRENT SUB_PROCESSOR IDLEDISABLE 000`

`PowerCfg /SETACTIVE SCHEME_CURRENT`

https://superuser.com/questions/1060567/cpu-constantly-at-100-in-task-manager-but-not-in-process-explorer?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa