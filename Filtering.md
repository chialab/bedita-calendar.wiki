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

## Use filters in controller

The `Calendar` component can be used to get actual filter values passed via query params. For example, you can load events filtering by search query:

```php
$query = $this->Objects->loadObjects(['query' => $this->Calendar->getSearchFilter()], 'events');
```

Or collect events with specific categories and tags:

```php
// get events with at least one category filter
if (!empty($this->Calendar->getCategoriesFilter())) {
    $query = $this->Categories->filterByCategories($query, $this->Calendar->getCategoriesFilter());
}

// get events with all tag filters
if (!empty($this->Calendar->getTagsFilter())) {
    $tags = $this->Calendar->getTagsFilter();
    foreach ($tags as $tag) {
        $query = $this->Tags->filterByTags($query, [$tag]);
    }
}
```

```php

```

## Create filters form