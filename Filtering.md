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

## Create filters form

Then, you can use the [Calendar helper](./View-helper) to generate the filter form. If you want to use the `<form is="calendar-filters">` Custom Element [see [Usage](./Home#usage)], use the `Calendar.createFiltersForm` method:

```twig
{{ Calendar.createFiltersForm(null, { class: 'column' })|raw }}
  ...
{{ Calendar.closeFiltersForm()|raw }}
```

In the form, you can now render each control supported by plugin:

**Category filters**
```twig
{% if categories is not empty %}
    <ul>
        {% for category in categories %}
            <li>
                {{ Calendar.categoryControl(category.label, category)|raw }}
            </li>
        {% endfor %}
    </ul>
{% endif %}
```

**Tag filters**
```twig
{% if tags is not empty %}
    <ul>
        {% for tag in tags %}
            <li>
                {{ Calendar.tagControl(tag.label, tag)|raw }}
            </li>
        {% endfor %}
    </ul>
{% endif %}
```

**Date filter**
```twig
<fieldset>
    {{ Calendar.dayControl()|raw }}
    {{ Calendar.monthControl()|raw }}
    {{ Calendar.yearControl()|raw }}
</fieldset>

{{ Form.button(__('search'), s{ type: 'submit' })|raw }}

```

**Day filter**
```twig
{{ Calendar.rangeControl({
    'today': __('today'),
    'tomorrow': __('tomorrow'),
    'this-week': __('this week'),
    'this-weekend': __('this weekend'),
    'this-month': __('this month'),
})|raw }}
```

**Query filter**
```twig
{{ Calendar.searchControl()|raw }}
```

**Reset filters**
```twig
{{ Calendar.resetControl(__('reset'))|raw }}
```