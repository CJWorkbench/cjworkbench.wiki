Parameters have two aspects: _data_ (`DType`) and _field format_ (`FType`). _data_ is what is passed to a module's `render()`: it loosely follows JSON. _field format_ is what is _displayed_ to the user: it loosely follows our React components.

For instance: if we're displaying a checkbox: `FType=checkbox`, `DType=boolean`.

To add an `FType`:

Server side:

- Add the type to `properties.parameters.items.properties.type` in `server/models/module_spec_schema.yaml`
- Add the type to the `ParamField.FType` enum in `server/models/param_field.py`
- Add a case in `def dtype(self)` for the new `FType`, mapping it to an existing `DType`
- Test the new conversion in `server/tests/models/test_param_field.py`

Client side:

- Create a new React component in a new file that renders the UI for the component
- Add a case to the lookup on component type in `WfParameter.js`
- Jest tests for the above