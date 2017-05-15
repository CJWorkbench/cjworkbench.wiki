Server side:

- Add the type to the list in `ParameterSpec`
- Add a field to store the default value in `ParameterSpec`, if there isn't already a field of a type that will work (currently we have int, float, text, boolean)
- Add mapping to a human readable string in `ParameterSpec.__str__`
- Add a field to store the current value in `ParameterVal`, if there isn't already a field of a type that will work 
- Map the new parameter type to the field name, in views/parameters.py `parameterval_detail`
- Python tests for all the above

Client side:
- Create a new React component in a new file that renders the UI for the component
- Add a case to the switch on component type in WfParameter.py
- Jest tests for the above