# Files and folders in the code:

## **alerts**

**Command Handlers** - `index.js` file receives the interaction object from new-alert command and calls specific handler in the this folder based on the type of alert.  

**Factories** - they receive all the necessary variables for the specific type of alert and create 2 alert objects - 1 extra for database (without methods).

**Checks** - `Alerts_checks.start_checks` in `index.js` starts all checks in database. Other files are for specific alerts checks.

**db_alert_to_alert.js** - `db_alert_to_alert` gets alert from db object and returns full alert object (with methods) with `Alerts_factories`.

**general.js** - `Alerts_general` object contains general functions for alerts - generate new codes for alerts, add alert, delete alert, etc.

## **commands**

- these files are command builders - they set names, descriptions, options of commands and define their actions - mostly using other functions like `Message_constructors` for responses.

## **events**

Event listeners for these events:

**interactionCreate** - calls used command action and logs errors if they occur, logs commands used.

**ready** - stores emojis and client, starts alert checks, starts status logging loop.

## **helper_functions**

- these files contain some additional helper functions for specific stuff and general for general functions. 

## **message_constructors**

- these files get command interaction and options used as parameters and they return message to return. For example when someone uses `/item 1` command, it gets the info about the item, formats the info into the embed and creates buttons. (they are used when buttons are clicked too, then some data may be parameter too).

## **test_commands**

- same as commands, but these are guild only commands for testing and development.

## **torn**

- just some Torn data, like company info, item list, country codes, etc.

## **database**

- file, that handles database operations - loading on launch, changing the database, providing data to other files.

## **database**

- file, that handles database operations - loading on launch, changing the database, providing data to other files.