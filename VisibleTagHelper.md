When set to `true`, this tag helper will hide contents of its element. Instead of:

    @if(Model.SomeBooleanProperty) {
        <div>This is displayed only when SomeBooleanProperty is true.</div>
    }

use:

    <div visible="Model.SomeBooleanProperty">This is displayed only when SomeBooleanProperty is true.</div>