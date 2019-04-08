This tag helper will create list of checkboxes or radiobuttons to select values. It's visual alternative to `select` tag.

## Syntax

    <checkbox-list 
        asp-for="Input.CheckboxSelectedValues" 
        asp-items="Model.CheckboxListItems" 
        class="checkboxlist" />

## Attributes

* **asp-for** - model expression pointing to property to be used for this control.
* **asp-item** - name of `IEnumerable<SelectListItem>` property containing list of items.
* **class** - CSS class applied to unordered list of controls.
* **control-type** - may be `CheckBox` (default) or `RadioButton`.

## Notes

The control renders as standard unordered list (`ul` and `li`). It's up to developer to style it properly, ie.:

    ul.checkboxlist {
        margin: 0;
        padding: 0;
        list-style-type: none;
    }

