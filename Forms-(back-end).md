Forms can be easily built with template components, located in modules\Admin\Resources\views\components\.

This is a sample form for update (patch) an item ($item). The Ajax form validation can be achieved by adding 'form-validate' class to a form. It also requires to have some modifications done in controller. 

Let's take a look at the form first:

    <form method="POST" 
        action="{{ route('sampleRoute.name', [$item]) }}" 
        class="form-horizontal form-validate"
    >
        {{ csrf_field() }}
        {{ method_field('patch') }}
        @include ('admin::components.form.text', [
            'label' => 'Title',
            'field' => 'title',
            'class' => 'custom-class'
            'placeholder' => 'Enter title',
            'errors' => $errors->itemErrors,
            'entity' => $item,
            'inline' => true,
        ])
        @include ('admin::components.form.order', [
            'errors' => $errors->itemErrors,
            'sortOrder' => $item->sort_order,
            'inline' => true,
        ])
        @include ('admin::components.form.submit', [
            'button' => 'Update item',
            'type' => 'success',
            'inline' => true,
        ])
    </form>

And now let's explain the properties for all of the field types:

##Text input field
Open the input field:
<pre><code>@include ('admin::components.form.text', [</code></pre>
Set label text (optional):
<pre><code>'label' => 'Title',</code></pre>
Set input field name:
<pre><code>'field' => 'title',</code></pre>
Apply a custom class name to input field (optional):
<pre><code>'class' => 'custom-class'</code></pre>
Set placeholder text (optional):
<pre><code>'placeholder' => 'Enter title',</code></pre>
Set custom error bag (optional, default: $errors):
<pre><code>'errors' => $errors->itemErrors,</code></pre>
Set item object (optional, usually used on form for item update):
<pre><code>'entity' => $item,</code></pre>
Set form layout to inline (optional):
<pre><code>'inline' => true,</code></pre>
Close the input field:
<pre><code>])</code></pre>