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
* `getDaysInMonth($year, $month)`: get the length of the month
* `getFilter($param)`: get the value of a calendar filter [see [Filtering](./Filtering)]
* `getFilterParams()`: get the list of query params used for filtering [see [Filtering](./Filtering)]
* `getFilterParam($param)`: get the query param name used for filtering [see [Filtering](./Filtering)]
* `getStartDate()`: get the start date of the computed range to render calendar events
* `getEndDate()`: get the end date of the computed range to render calendar events