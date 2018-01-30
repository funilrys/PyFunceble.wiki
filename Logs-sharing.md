Since PyFunceble has the `--share-logs` option, we invite you to share your logs!

# Table of content

- [What do we share/ collect?](#what-do-we-share-collect)
- [How to share logs?](#how-to-share-logs)

  - [Permanent method](#permanent-method)
  - [Temporary method](#temporary-method)

--------------------------------------------------------------------------------

# What do we share/ collect?

We only collect when the following actions/events are encountered:

- The script finds and generate logs into `output/logs/no_referer/`

  - Shared/posted informations:

    - The extension of the currently tested domain.

  - Shared/posted to `http://pyfunceble.funilrys.com/api/no-referer`

- The script find and generate logs into `output/logs/date_format/`

  - Shared/posted informations:

    - The extracted date.
    - The currently tested domain name.
    - The matched whois server (from `iana-domains-db.json`)

  - Shared/posted to `http://pyfunceble.funilrys.com/api/date-format`

# How to share logs?

```
 _______ _                 _           __           
|__   __| |               | |         / _|          
   | |  | |__   __ _ _ __ | | _____  | |_ ___  _ __
   | |  | '_ \ / _` | '_ \| |/ / __| |  _/ _ \| '__|
   | |  | | | | (_| | | | |   <\__ \ | || (_) | |   
   |_|  |_| |_|\__,_|_| |_|_|\_\___/ |_| \___/|_|   


     _                _                                      
    | |              (_)                                     
 ___| |__   __ _ _ __ _ _ __   __ _   _   _  ___  _   _ _ __
/ __| '_ \ / _` | '__| | '_ \ / _` | | | | |/ _ \| | | | '__|
\__ \ | | | (_| | |  | | | | | (_| | | |_| | (_) | |_| | |   
|___/_| |_|\__,_|_|  |_|_| |_|\__, |  \__, |\___/ \__,_|_|   
                               __/ |   __/ |                 
                              |___/   |___/                  
 _                   _
| |                 | |
| | ___   __ _ ___  | |
| |/ _ \ / _` / __| | |
| | (_) | (_| \__ \ |_|
|_|\___/ \__, |___/ (_)
          __/ |        
         |___/
```

## Permanent method

To Permanently activate the logs sharing simply add `--share-logs` to your installation arguments. This way, everytime you execute `PyFunceble.py` if it logs something, it becomes automatically shared with our API.

Here is an example:

```
$ ./tool.py --share-logs --installation
```

## Temporary method

**Please note that if you do the following after you used the permanent method, noting is shared with our API.**

To reset the previous changes please execute:

```
$ ./tool.py --production && ./tool.py --installation
```

or

```
$ ./tool.py --update && ./tool.py --installation
```

To share your logs only in the current execution simply add `--share-logs` to your execution arguments.

Here is an example:

```
$ ./PyFunceble.py --share-logs --plain --split -f path_to_the_list_to_test
```

--------------------------------------------------------------------------------

```
_______ _                 _           __           
|__  __| |               | |         / _|          
  | |  | |__   __ _ _ __ | | _____  | |_ ___  _ __
  | |  | '_ \ / _` | '_ \| |/ / __| |  _/ _ \| '__|
  | |  | | | | (_| | | | |   <\__ \ | || (_) | |   
  |_|  |_| |_|\__,_|_| |_|_|\_\___/ |_| \___/|_|   


                 _    _             
                | |  (_)            
 _ __ ___   __ _| | ___ _ __   __ _
| '_ ` _ \ / _` | |/ / | '_ \ / _` |
| | | | | | (_| |   <| | | | | (_| |
|_| |_| |_|\__,_|_|\_\_|_| |_|\__, |
                               __/ |
                              |___/
 _____       ______                    _     _              
|  __ \     |  ____|                  | |   | |             
| |__) |   _| |__ _   _ _ __   ___ ___| |__ | | ___    __ _
|  ___/ | | |  __| | | | '_ \ / __/ _ \ '_ \| |/ _ \  / _` |
| |   | |_| | |  | |_| | | | | (_|  __/ |_) | |  __/ | (_| |
|_|    \__, |_|   \__,_|_| |_|\___\___|_.__/|_|\___|  \__,_|
        __/ |                                               
       |___/                                                
 _          _   _              _              _   _
| |        | | | |            | |            | | | |
| |__   ___| |_| |_ ___ _ __  | |_ ___   ___ | | | |
| '_ \ / _ \ __| __/ _ \ '__| | __/ _ \ / _ \| | | |
| |_) |  __/ |_| ||  __/ |    | || (_) | (_) | | |_|
|_.__/ \___|\__|\__\___|_|     \__\___/ \___/|_| (_)
```
