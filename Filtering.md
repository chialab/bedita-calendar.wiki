A calendar view may offer a large list of filters and state anchors. Those controls can be configured using the `Calendar` component and controlled in view using the `Calendar` helper for convenience.

## Configure URL query params

When loading the component, you can configure the name of the query params used to filter events in controller.

```php
$this->loadComponent('Chialab/Calendar.Calendar', [
    'params' => [
        'date' => 'date',
        'range' => 'range',
        'categories' => 'categories',
        'tags' => 'tags',
        'search' => 'q',
        'day' => 'day',
        'month' => 'month',
        'year' => 'year',
    ],
]);
```

## Use filters in Controller

## Create filters form