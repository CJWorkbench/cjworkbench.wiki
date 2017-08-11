Server side:

- Add the type to the list in `ParameterSpec`
- Add logic to check that a string can be converted to the correct type in `ParameterVal.set_value()`
- Consider adding a type-checking getter (e.g. `get_param_footype()`) to `WfModule`
- Make it createable: recognize the type string in `initmodules.py`
- Python tests for all the above, especially in `test_parameterspec.py`, `test_parameterval.py` and `test_initmodules.py`

Client side:
- Create a new React component in a new file that renders the UI for the component
- Add a case to the lookup on component type in `WfParameter.js`
- Jest tests for the above