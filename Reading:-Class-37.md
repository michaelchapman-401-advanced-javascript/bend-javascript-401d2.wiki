Notes on React forms:

- HTML forms work differently in React.
  - It is usually handled by the component rather than the DOM
  - Usually implemented using controlled components

- Each input element gets a component of its own which is called a "dumb component".
  - The container component is responsible for maintaining the state. 
  - The containers state is where the forms data gets stored. 
  - Therefore when used with redux some changes will have to occur

- When using forms with redux you will need to have a formReducer as well as integrate the forms functionality with the redux state stores. 
  - This is because with redux state isn't controlled locally but rather through redux in the state store 
  - when your form modifies state it should modify the data in the state store rather than the local component. 

An example of a basic react form could look like this:
```
<Form
  // This is the schema of the form
  schema={this.state.schema}
  uiSchema={uiSchema}
  // This is the forms data
  formData={this.props.players[this.props.id]}
  // This is the submission
  onSubmit={this.handleSubmit}
/>

// the schema for this form could look like this
{
  "title": "players",
  "type": "object",
  "properties": {
    "name": {
      "type": "string"
    },
    "position": {
      "type": "string",
      "enum": [
        "P",
        "C",
        "1B",
        "2B",
        "3B",
        "SS",
        "LF",
        "RF",
        "CF"
      ]
    },
    "throws": {
      "type": "string",
      "enum": [
        "R",
        "L"
      ]
    },
    "bats": {
      "type": "string",
      "enum": [
        "R",
        "L"
      ]
    },
    "team": {
      "type": "string"
    },
    "_id": {
      "type": "string",
      "pattern": "^[0-9a-fA-F]{24}$"
    },
    "__v": {
      "type": "number"
    }
  },
  "required": [
    "name",
    "position",
    "throws",
    "bats",
    "team"
  ]
}
```