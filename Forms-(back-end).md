Forms can be easily built with template components, located in modules\Admin\Resources\views\components\.

This is a sample form for update (patch) an item ($item). The Ajax form validation can be achieved by adding 'form-validate' class to a form. It also requires to have some modifications done in controller. Let's take a look at the form first:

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
            'next' => $item->sort_order,
            'inline' => true,
        ])
        @include ('admin::components.form.submit', [
            'button' => 'Update item',
            'type' => 'success',
            'inline' => true,
        ])
    </form>
