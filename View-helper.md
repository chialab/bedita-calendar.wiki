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