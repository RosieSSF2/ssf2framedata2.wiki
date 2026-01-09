Every character json file has the same formatting with some flexibility. I'm not nearly knowledgeable enough to be able to give specifics on how the python code reads the json file, all I know is that it works fine most of the time (the degrees symbol is not interpreted correctly, hence why I've had to stop using it when listing a moves launch angle). Each file contains multiple moves which are formated as follows:

    "Move Name": {
        "Hitboxes": {
            "Hit 1": {
                "Property A": "",
                "Property B": "",
                ...
            },
            "Hit 2": {
                "Property A": "",
                "Property B": "",
                ...
            },
            ...
        },
        "Images": {
			"Full Speed": {
				"Hit 1": "",
				"Hit 2": "",
				...
			},
			"Slowmo": {
				"Hit 1": "",
				"Hit 2": "",
				...
            }
        }
    },

*I have created a script to transcribe information from the database used in the previous repository to a json file, if you are more comfortable using the database then I encourage you to use the database and the script though you will sacrifice clarity in move descriptions.*

If a move only has one hit then I list the hit name as the move name.

Up to 23 hits can be listed under one move; Discord has a limit of 25 buttons per message, and there will be two buttons for slowmo and full speed gifs. The names of the hits must match **exactly** in the hitboxes section and the images section otherwise the command for that move will not work. The move name in the JSON file **must** be included in the move list for that character in hitboxes.py. It is recommended to have a blank json file (all moves listed, but no properties filled out) to avoid typos or other accidents which could cause problems. 

Any property can be listed for any move. You are encouraged to be as specific as you want (e.g. listing "sweetspot active frames" and "sourspot active frames").

#### Notation Used
While there is no strict guide to be adhered to, there are some notations which have been used for most of the characters added. This is being used less and less now that any property can be listed, it is much easier to be specific that way.
- When there is a sweetspot and there is a sourspot on overlapping active frames I would list the angles as sweetspot/sourspot. This can be circumvented by listing sweetspot angle and sourspot angle seperately
- When there is a sweetspot and there is a sourspot on concurrent active frames I list the active frames as X-Y, I-J. Angles are similarly listed as sweetspot angle, sourspot angle.