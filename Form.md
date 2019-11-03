## Here we will see how to create forms using formik:

### Step 1:

Define the validation part by creating a field schema by doing this initailly, you can keep track of all the fields you want to create and their properties.

```
import { minLength, required, validate, maxLength } from '@gqlapp/validation-common-react';
```

```
const componentNameFormSchema = {
    fieldA: [required, minLength(3)],
    fieldB: [required, maxLength(10)],
    fieldC: []
}
```

- 'required' means that the user cannot skip this field.

### Step 2:

Next, define default values for corresponding fields, submission handling, and validation by linking the above schema with the values.

```
import { withFormik } from 'formik';

const ComponentNameWithFormik = withFormik({
  // By default is false, self explanatory.
  enableReinitialize: true,

  // Assign the default values with respect to names of the fields default values may be assigned from props or hard coded.
  mapPropsToValues: props => ({
    fieldA: '',
    fieldB: props && props.fieldB ? props.fieldB : '',
    fieldC: 'fieldC'
  }),

  // Form submission handling, this part recieves an input called values i.e values of the form field entered by the user
  async handleSubmit(
    values
  ) {
    console.log('values', values);
  },

  // Link the schema created initailly with the values.
  validate: values => validate(values, componentNameFormSchema),

  displayName: 'Forms' // helps with React DevTools
});
```

### Step 3:

Create form component and add fields

```
import { Form } from 'antd';
import { RenderField, Button } from '@gqlapp/look-client-react';
import { FieldAdapter as Field } from '@gqlapp/forms-client-react';

class ComponentName extends Component {
  render() {
    // While using formik the formik passed some helpful tools to the components such as touched, setinitialvalues etc through props to the component.
    const { values, handleSubmit } = this.props;

    return (
      <Form onSubmit={handleSubmit}>
        <Field name="fieldA" component={RenderField} placeholder="bleh" type="text" label="FieldA" value={values.fieldA} />
        <Field name="fieldB" component={RenderField} placeholder="bleh" type="text" label="FieldA" value={values.fieldB} />
        <Field name="fieldC" component={RenderField} placeholder="bleh" type="text" label="FieldA" value={values.fieldC} />
        <Button type="submit">Submit</Button>
      </Form>
    );
  }
}
```

Step 4:

Link the component with the properties defined in Step 2

```
export default ComponentNameWithFormik(ComponentName);
```

### Basic form Skeleton

```
import React, { Component } from 'react';
import { Form } from 'antd';
import PropTypes from 'prop-types';
import { withFormik } from 'formik';
import { RenderField, Button } from '@gqlapp/look-client-react';
import { minLength, required, validate, maxLength } from '@gqlapp/validation-common-react';
import { FieldAdapter as Field } from '@gqlapp/forms-client-react';

const formsFormSchema = {
  fieldA: [required, minLength(3)],
  fieldB: [required, maxLength(10)],
  fieldC: []
};

class Forms extends Component {
  render() {
    const { values, handleSubmit } = this.props;
    return (
      <Form onSubmit={handleSubmit}>
        <Field
          name="fieldA"
          component={RenderField}
          placeholder="bleh"
          type="text"
          label="FieldA"
          value={values.fieldA}
        />
        <Field
          name="fieldB"
          component={RenderField}
          placeholder="bleh"
          type="text"
          label="FieldA"
          value={values.fieldB}
        />
        <Field
          name="fieldC"
          component={RenderField}
          placeholder="bleh"
          type="text"
          label="FieldA"
          value={values.fieldC}
        />
        <Button color="primary" type="submit">
          Submit
        </Button>
      </Form>
    );
  }
}

Forms.propTypes = {
  values: PropTypes.object,
  handleSubmit: PropTypes.func
};

const FormsWithFormik = withFormik({
  mapPropsToValues: props => ({
    fieldA: '',
    fieldB: props.fieldB ? props.fieldB : '',
    fieldC: 'fieldC'
  }),
  handleSubmit(
    values,
    {
      props: { onSubmit }
    }
  ) {
    console.log('values', values);
    // onSubmit();
  },
  validate: values => validate(values, formsFormSchema),
  displayName: 'Forms' // helps with React DevTools
});

export default FormsWithFormik(Forms);
```
