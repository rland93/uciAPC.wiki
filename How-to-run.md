While in the virtual env, type `python runController.py -h` to open the help page or add the arguments below:

optional arguments:
  + `-h, --help`        show this help message and exit

  + `--batch`           option to batch patients. If selected you must specify an upper and lower range with `-upper` and `-lower`.

  + `-patient PATIENT`  patientID (number 1-30), if not using --batch

  + `-lower LOWER`     lower ID of batch range

  + `-upper UPPER`      upper ID of batch range

  + `-rt [RT]`          run time in hours. 6 hours if no arg given.

  + `--view`            animate simulation