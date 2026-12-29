# TimeKeeper

[![Latest Stable Version](https://poser.pugx.org/midnite81/timekeeper/version)](https://packagist.org/packages/midnite81/timekeeper) [![Total Downloads](https://poser.pugx.org/midnite81/timekeeper/downloads)](https://packagist.org/packages/midnite81/timekeeper) [![Licence](https://poser.pugx.org/midnite81/timekeeper/license.svg)](https://packagist.org/packages/midnite81/timekeeper)

Use Eloquent scopes to find records whose time periods overlap, contain or exactly match a given interval.

## Installation

Version 2 requires PHP 8.2 or later in the 8.x series and Laravel 12.77 or later in the 12.x series.

```bash
composer require "midnite81/timekeeper:^2.0"
```

## Check a booking

Add the trait to your Eloquent model. No service provider is required.

```php
use Illuminate\Database\Eloquent\Model;
use Midnite81\TimeKeeper\Traits\TimeKeeper;

class Booking extends Model
{
    use TimeKeeper;
}
```

Pass the start and end of the period in the same time zone as the stored values. The default columns are `start_time` and `end_time`.

```php
$start = '2027-01-15 09:00:00';
$end = '2027-01-15 10:00:00';

$hasOverlap = Booking::overlapsWith($start, $end)->exists();
$exactMatches = Booking::exactMatch($start, $end)->get();
```

For a table with different column names, pass them as the third and fourth arguments.

```php
$hasOverlap = Booking::overlapsWith($start, $end, 'starts_at', 'ends_at')->exists();
```

## Period relationships

![Diagram showing how the start and end of two periods relate](diagram/relationships.png)

See the [scope implementations](src/Traits/TimeKeeper.php) for the comparisons used at each boundary.

## Upgrading from 1.x

Upgrade the host application first. Version 2 drops Laravel 5–7 support. The trait now lives in `TimeKeeper.php` to match its class name on case-sensitive filesystems. Use the exact capitalisation shown above.
