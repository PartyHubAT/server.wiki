# How to develop a game for PartyHub
## Create the info file
<!-- Explanation and example file -->
## Create the main server file
<!-- Explanation and example file -->
## Create the settings file
The Settings.js file is structured in such a way that there are always two properties. The property Form contains information about the individual input fields and the property DefaultValues contains the default values for these properties.
<img width="616" alt="image" src="https://user-images.githubusercontent.com/14278454/153576137-62591ba0-1f51-4f53-a208-2e627f6f555c.png">

Each input field can consist of a specific 'type', which can be: Number, String, Checkbox or Select. The type of the input field is identified in a string. Furthermore, each input field has a 'label' and a 'displayName' and can optionally be 'required'.

### Example
To get a good overview, it is worth taking a look at the settings.js example.
![image](https://user-images.githubusercontent.com/14278454/153590667-24441056-71ad-4ec6-a37e-e21d3627e0a0.png)


### Default values
In the Settings.js file, so-called default values can be set for all fields. These are then preselected during selection or are used if no values are set by the host. The respective property in the defaultValues object must then have the same name as the input money in the form object.

### Number
If it is a Number field, it can also have min or max values.

### String
If it is a String field, it can also have min or max values.

### Checkbox
If it is a Checkbox field, it does not support any extra properties.

### Select

If it is a select field, it may also have the option of whether multiple selection is possible. If this is desired, the 'multiple' value must be set to true. Furthermore, you can specify the available options for single or multi-select with an array in the 'options' property.
## Create your game app
### Choose your technology
<!-- Everything is allowed -->
### Interacting with the server
<!-- Socket.io, how to get a socket instance and important events -->
### Development workflow
<!-- Super short explanation of the dev-server and link its wiki -->
<!-- How to add the built game to the server -->