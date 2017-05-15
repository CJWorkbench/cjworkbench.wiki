Server side:

- Add the type to the list in `ParameterSpec`
- Add a field to store the default value in `ParameterSpec`, if there isn't already a field of a type that will work (currently we have int, float, text, boolean)
- Add a field to store the current value in `ParameterVal`, if there isn't already a field of a type that will work 
- Add mapping to a human readable string in `ParameterVal.__str__`
- Make it readable: edit the `ParameterVal` serializer in serializers.py
- Make it writeable: map the new parameter type to the field name, in views/parameters.py `parameterval_detail`
- Make it creatable: assign appropriate default value in initmodules.py
- Python tests for all the above

Client side:
- Create a new React component in a new file that renders the UI for the component
- Add a case to the switch on component type in WfParameter.py
- Jest tests for the above