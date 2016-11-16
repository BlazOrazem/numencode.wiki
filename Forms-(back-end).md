Forms can be easily built with template components, located in modules\Admin\Resources\views\components\.

This is a sample form for update (patch) an item ($item). The Ajax form validation can be achieved by adding 'form-validate' class to a form. It also requires to have some modifications done in controller. 

Let's take a look at the form first:

    <form method="POST" 
        action="{{ route('sampleRoute.name', [$item]) }}" 
        class="form-horizontal form-validate">
        {{ csrf_field() }}
        {{ method_field('patch') }}
        @include ('admin::components.form.text', [
            'label'       => 'Title',
            'field'       => 'title',
            'class'       => 'custom-class'
            'placeholder' => 'Enter title',
            'entity'      => $item,
            'errors'      => $errors->itemErrors,
            'inline'      => true,
        ])
        @include ('admin::components.form.checkbox', [
            'label'     => 'Checkbox',
            'field'     => 'is_checkbox',
            'isChecked' => $item->is_admin,
            'type'      => 'success',
            'inline'    => true,
        ])
        @include ('admin::components.form.order', [
            'sortOrder' => $item->sort_order,
            'errors'    => $errors->itemErrors,
            'inline'    => true,
        ])
        @include ('admin::components.form.submit', [
            'button' => 'Update item',
            'type'   => 'success',
            'inline' => true,
        ])
    </form>

And now let's explain the properties for all of the field types:

##Text input field
Open the input field form group:
<pre><code>@include ('admin::components.form.text', [</code></pre>
Set label text (optional):
<pre><code>'label' => 'Title',</code></pre>
Set input field name:
<pre><code>'field' => 'title',</code></pre>
Apply a custom class name to input field (optional):
<pre><code>'class' => 'custom-class'</code></pre>
Set placeholder text (optional):
<pre><code>'placeholder' => 'Enter title',</code></pre>
Set item object (optional, usually used on form for item update):
<pre><code>'entity' => $item,</code></pre>
Set custom error bag (optional, default: $errors):
<pre><code>'errors' => $errors->itemErrors,</code></pre>
Set form layout to inline (optional):
<pre><code>'inline' => true,</code></pre>
Close the form group:
<pre><code>])</code></pre>

##Checkbox field
Open the checkbox field form group:
<pre><code>@include ('admin::components.form.checkbox', [</code></pre>
Set label text (optional):
<pre><code>'label' => 'Checkbox',</code></pre>
Set input field name:
<pre><code>'field' => 'is_checkbox',</code></pre>
Set item boolean property (optional, usually used on form for item update):
<pre><code>'isChecked' => $item->is_checkbox,</code></pre>
Set the checkbox type/color (optional, default: success):
<pre><code>'type' => 'success',</code></pre>
Set form layout to inline (optional):
<pre><code>'inline' => true,</code></pre>
Close the form group:
<pre><code>])</code></pre>

##Sort order input field
Open the sort order input field form group:
<pre><code>@include ('admin::components.form.order', [</code></pre>
Set order value (optional, default: 0):
<pre><code>'sortOrder' => 100,</code></pre>
Set custom error bag (optional, default: $errors):
<pre><code>'errors' => $errors->itemErrors,</code></pre>
Set form layout to inline (optional):
<pre><code>'inline' => true,</code></pre>
Close the form group:
<pre><code>])</code></pre>

##Submit button
Open the submit button form group:
<pre><code>@include ('admin::components.form.submit', [</code></pre>
Set the text on the button (optional, default: Submit):
<pre><code>'button' => 'Create item',</code></pre>
Set the button type/color (optional, default: success):
<pre><code>'button' => 'warning',</code></pre>
Set form layout to inline (optional):
<pre><code>'inline' => true,</code></pre>
Close the form group:
<pre><code>])</code></pre>