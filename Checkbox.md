# CheckboxComponent.js

<p>
The check-box component will give us a <code>boolean</code> control variable that holds the state of the implementing component.  We can use this anywhere we need user driven control or verification for some task. For example, if a user wishes to make their latest accomplishment public, we provide the check-box component as a means of telling the application to do so.
</p>

## Usage
<p>First we import the component from the components directory.</p>
<p><code>import CheckBox from './components/CheckBoxComponent'</code></p>
<p>Next we declare a label for the component. </p>
<p><code>const checkBoxLabel = 'labelName';</code></p>
<p>Finally we insert our check-box into the div we wish to use it in.</p>
<p> <code> \<CheckBox\> </code> <code> label={checkBoxLabel} </code> <code> </CheckBox> </code> </p>