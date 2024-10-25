Welcome to the codeigniter3-wire wiki!

```php
<?php
// application/components/Counter.php

require_once(APPPATH . '/core/CI_Component.php');

class Counter extends CI_Component
{
  var $counter = 0;

  function increment()
  {
    $this->counter++;
  }

  function decrement()
  {
    $this->counter--;
  }

  function render()
  {
    return $this->view('components/counter', ['counter' => $this->counter]);
  }
}

```

```php
<!-- application/views/components/counter.php -->
<div data-controller="counter">
  <p>
    <button data-action="click->counter#decrement">Decrement</button>
    <span data-counter-target="counter">
      <?php echo $counter; ?>
    </span>
    <button data-action="click->counter#increment">Increment</button>
  </p>
</div>
```

Load the component into the view

```php
<?php $this->load->component('counter'); ?>
```