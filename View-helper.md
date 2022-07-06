## Usage

Add the `Calendar` helper to the `AppView`.

**AppView.php**

```php
class AppView extends BaseAppView
{
    /** {@inheritDoc} */
    public function initialize()
    {
        parent::initialize();

        $this->loadHelper('Chialab/Calendar.Calendar');
    }
}
```

## API

* `getMonths()`: get the list of months
* `getDaysInMonth(int $year, int $month): array`: get the length of the month
* `getFilter(string $param): mixed`: get the value of a calendar filter [see [Filtering](./Filtering)]
* `getFilterParams(): array`: get the list of query params used for filtering [see [Filtering](./Filtering)]
* `getFilterParam(string $param): string`: get the query param name used for filtering [see [Filtering](./Filtering)]
* `getStartDate(): FrozenTime`: get the start date of the computed range to render calendar events
* `getEndDate(): FrozenTime|null`: get the end date of the computed range to render calendar events
* `generateFilters(array $filters, ?bool $keepActive): array`: generate query params
* `createFiltersForm($context, $options): string`: generate a `calendar-filters` form [see [Filtering](./Filtering)]
* `closeFiltersForm(): string`: close the `calendar-filters` form
* `searchControl(?array $options): string`: create an input for search [see [Filtering](./Filtering)]
* `dayControl(?array $options): string`: create an input for day filter [see [Filtering](./Filtering)]
* `monthControl(?array $options): string`: create an input for month filter [see [Filtering](./Filtering)]
* `yearControl(?array $options): string`: create an input for year filter [see [Filtering](./Filtering)]
* `categoryControl(string $label, $category, ?array $options): string`: create checkbox input for category filter [see [Filtering](./Filtering)]
* `tagControl(string $label, $tag, ?array $options): string`: create radio input for tag filter [see [Filtering](./Filtering)]
* `resetControl(string $label, ?array $options): string`: generate a link that resets all filters

## Examples

Create a link to a specific calendar date:

```twig
<a href="{{ Url.build({ '?': Calendar.generateFilters({ range: [Calendar.getStartDate().addDays(7)] }) }}">
    View next 7 days
</a>
```
