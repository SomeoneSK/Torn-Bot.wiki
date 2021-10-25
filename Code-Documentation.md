## **Alerts**

**Command Handlers** - `index.js` file receives the interaction object from new-alert command and calls specific handler in the this folder based on the type of alert.  

**Factories** - they receive all the necessary variables for the specific type of alert and create 2 alert objects - 1 extra for database (without menthods).

**Checks** - `Alerts_checks.start_checks` in `index.js` starts all checks in database. Other files are for specific alerts checks.

**db_alert_to_alert.js** - `db_alert_to_alert` gets alert from db object and returns full alert object (with methods) with `Alerts_factories`

**general.js** - `Alerts_general` object contains general functions for alerts - generate new codes for alerts, add alert, delete alert, etc.

## **Commands**

- these files are command builders - they set names, descriptions, options of commands and define their actions - mostly using other functions like `Message_constructors` for responses

## **Events**

Event listeners for these events:

**interactionCreate** - calls used command action and logs errors if they occur, logs commands used

**ready** - stores emojis and client, starts alert checks, starts status logging loop