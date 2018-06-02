Since PyFunceble has the `--share-logs` option, we invite you to share your logs!


<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [What do we share/ collect?](#what-do-we-share--collect)
- [How to share logs?](#how-to-share-logs)
    - [Note for recent users](#note-for-recent-users)
    - [Older version ? No problem we get you covered!](#older-version-no-problem-we-get-you-covered)
        - [Permanent method](#permanent-method)
        - [Temporary method](#temporary-method)

<!-- /code_chunk_output -->

* * *

# What do we share/ collect?

We only collect when the following actions/events are encountered:

*   The script finds and generates logs into `output/logs/no_referer/`

    *   Shared/posted information:

        *   The extension of the currently tested domain.

    *   Shared/posted to `http://pyfunceble.funilrys.com/api/no-referer`

*   The script find and generate logs into `output/logs/date_format/`

    *   Shared/posted information:

        *   The extracted date.
        *   The currently tested domain name.
        *   The matched whois server (from `iana-domains-db.json`)

    *   Shared/posted to `http://pyfunceble.funilrys.com/api/date-format`

# How to share logs?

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

## Note for recent users

If you use a version which is greater than `0.60.84-beta` the following is not required as the logs sharing is activated by default.

If you do not want to share your logs simply change

    share_logs:                   True

to

    share_logs:                   False

into your personal `.PyFunceble.yaml`.

## Older version ? No problem we get you covered!

### Permanent method

To Permanently activate the logs sharing simply replace `share_logs:                   False` with `share_logs:                   True` into your personal `config.yaml`.

This way, everytime you execute `PyFunceble.py` if it logs something, it becomes automatically shared with our API.

### Temporary method

**Please note that if you do the following after you activated the permanent method, noting is shared with our API.**

To share your logs only in the current execution simply add `--share-logs` to your execution arguments.

Here is an example:

    $ ./PyFunceble.py --share-logs --plain --split -f path_to_the_list_to_test

* * *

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
