pet.py contains the Pet class, which defines the basic properties of any token pet, including its history and states.<br /> 

***

**__init__(self, state_file='', initial_state=None, **kwargs)**<br />
Creator method. Takes a state JSON file, an initial state or keyword arguments to define initial states. If not supplied, uses defaults. <br />

Parameters<br />
* _initial_state_<br />
   is a dict containing initial values for the states. If empty, _state_file_ will be used if it exists. Otherwise default states will be created.<br />
* _state_file_ <br />
   designates a JSON file storing state information. If empty, 'state.json' will be used by default.<br />
* _**kwargs_<br />
   keyword argument wildcard is an alternate way to define initial state variables; overrides initial_state and state_file.

***
**increment_time()**<br />
Adjusts some states, e.g., hunger, as time progresses.<br />
***
**_update_state_file()**<br />
Updates state.json with the current state.
