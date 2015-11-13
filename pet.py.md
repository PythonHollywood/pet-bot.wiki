**__init__(self, state_file='', initial_state=None, **kwargs)**<br />
Creator method. <br />

Parameters<br />
_initial_state_<br />is a dict containing initial values for the states. If empty, _state_file_ will be used if it exists. Otherwise default states will be created.<br />
_state_file_ <br />designates a JSON file storing state information. If empty, 'state.json' will be used by default.<br />
_**kwargs_<br />
keyword argument wildcard is an alternate way to define initial state variables; overrides initial_state and state_file.