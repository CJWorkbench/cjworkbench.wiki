Server side:

- Add the type to the list in `ParameterSpec`
- Add logic to check that a string can be converted to the correct type in ParameterVal.set_value()
- Make it createable: recognize the type string in initmodules.py
- Python tests for all the above

Client side:
- Create a new React component in a new file that renders the UI for the component
- Add a case to the lookup on component type in WfParameter.py
- Jest tests for the above