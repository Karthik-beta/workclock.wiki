Migration is one line:

```python
import workclock.compat as businesstimedelta
```

`workclock.compat` mirrors businesstimedelta 1.0.1: `WorkDayRule`, `LunchTimeRule`, `HolidayRule`, `Rules` and `BusinessTimeDelta`, with the same arguments, defaults and operators. Every intentional difference will be listed in `MIGRATING.md` in the repository.
