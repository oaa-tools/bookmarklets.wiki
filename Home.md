Welcome to the bookmarklets wiki!

What information do we want to present for the elements associated with bookmarklets? This will differ depending on the class of elements (or rule category) for which the bookmarklet provides visualizations.

## Form-related elements

### input, select, textarea

* if [id], get label[for="<id>"] and get the label's text content
* input[type="submit|reset"] get value attribute (also note: has default value)

### button

* get text content

### label

* get descendant input, select, textarea elements

Possibly look for all label elements with "for" attributes.

Do we need a data structure for storing relationships?

* element (type, id, etc.)
* label
* association (id/for, encapsulation, aria-labelledby, aria-label, title

### fieldset, legend

* fieldsets can be nested, and each will contribute to acc. name
