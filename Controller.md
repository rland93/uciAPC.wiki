# The `Controller` class

## `policy` (must be implemented):

### Inputs:
observation - Observation of the patient state. A namedtuple defined in simglucose.simulation.env. It has CHO and CGM two entries. 

+ `reward` - current reward returned by environment

+ `done` - True, game over. False, game continues

+ `info` - additional information as key word arguments, simglucose.simulation.env.T1DSimEnv returns patient_name and sample_time

### Output:
`action` - a namedtuple defined at the beginning of this file. The controller action contains two entries: basal, bolus

## `reset` (must be implemented):

Method to reset the controller.

## Example:

    class blankController(Controller):
        def __init__(self, init_state):
            self.init_state = init_state
            self.state = init_state
Initialize variables

        def policy(self, observation, reward, done, **info):
            self.state = observation
            action = Action(basal=.03, bolus=0)
            return action

The policy is to give .03 units of basal and 0 units of bolus no matter what the observation is.

        def reset(self):
            self.state = self.init_state