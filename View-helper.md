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
* `createFiltersForm($context, $options): string`: like `Form::create`, but the result is a `calendar-filters` form [see [Filtering](./Filtering)]
* `closeFiltersForm(): string`: consistent alias to `Form::end`
* `searchControl($options): string`: create an input for search