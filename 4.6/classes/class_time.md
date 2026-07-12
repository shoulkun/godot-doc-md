:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#time .section}
[]{#class-time}

# Time

**Inherits:** :ref:\`Object\<class_Object\>\`

A singleton for working with time data.

::: {#description .classref-introduction-group .section}
## Description

The Time singleton allows converting time between various formats and
also getting time information from the system.

This class conforms with as many of the ISO 8601 standards as possible.
All dates follow the Proleptic Gregorian calendar. As such, the day
before [`1582-10-15`{.docutils .literal}](.pre) is
[`1582-10-14`{.docutils .literal}](.pre), not [`1582-10-04`{.docutils
.literal}](.pre). The year before 1 AD (aka 1 BC) is number
`0`{.docutils .literal}, with the year before that (2 BC) being
[`-1`{.docutils .literal}](.pre), etc.

Conversion methods assume \"the same timezone\", and do not handle
timezone conversions or DST automatically. Leap seconds are also not
handled, they must be done manually if desired. Suffixes such as \"Z\"
are not handled, you need to strip them away manually.

When getting time information from the system, the time can either be in
the local timezone or UTC depending on the `utc`{.docutils .literal}
parameter. However, the
:ref:\`get_unix_time_from_system()\<class_Time_method_get_unix_time_from_system\>\`
method always uses UTC as it returns the seconds passed since the [Unix
epoch](https://en.wikipedia.org/wiki/Unix_time){.reference .external}.

**Important:** The `_from_system`{.docutils .literal} methods use the
system clock that the user can manually set. **Never use** this method
for precise time calculation since its results are subject to automatic
adjustments by the user or the operating system. **Always use**
:ref:\`get_ticks_usec()\<class_Time_method_get_ticks_usec\>\` or
:ref:\`get_ticks_msec()\<class_Time_method_get_ticks_msec\>\` for
precise time calculation instead, since they are guaranteed to be
monotonic (i.e. never decrease).
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`get_date_dict_from_system\<class_Time_method_get_date_dict_from_system\>\`(utc: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`get_date_dict_from_unix_time\<class_Time_method_get_date_dict_from_unix_time\>\`(unix_time_val: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`           :ref:\`get_date_string_from_system\<class_Time_method_get_date_string_from_system\>\`(utc: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`String\<class_String\>\`           :ref:\`get_date_string_from_unix_time\<class_Time_method_get_date_string_from_unix_time\>\`(unix_time_val: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`get_datetime_dict_from_datetime_string\<class_Time_method_get_datetime_dict_from_datetime_string\>\`(datetime: :ref:\`String\<class_String\>\`, weekday: :ref:\`bool\<class_bool\>\`) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`get_datetime_dict_from_system\<class_Time_method_get_datetime_dict_from_system\>\`(utc: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`get_datetime_dict_from_unix_time\<class_Time_method_get_datetime_dict_from_unix_time\>\`(unix_time_val: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`           :ref:\`get_datetime_string_from_datetime_dict\<class_Time_method_get_datetime_string_from_datetime_dict\>\`(datetime: :ref:\`Dictionary\<class_Dictionary\>\`, use_space: :ref:\`bool\<class_bool\>\`) \|const\|
  :ref:\`String\<class_String\>\`           :ref:\`get_datetime_string_from_system\<class_Time_method_get_datetime_string_from_system\>\`(utc: :ref:\`bool\<class_bool\>\` = false, use_space: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`String\<class_String\>\`           :ref:\`get_datetime_string_from_unix_time\<class_Time_method_get_datetime_string_from_unix_time\>\`(unix_time_val: :ref:\`int\<class_int\>\`, use_space: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`String\<class_String\>\`           :ref:\`get_offset_string_from_offset_minutes\<class_Time_method_get_offset_string_from_offset_minutes\>\`(offset_minutes: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`get_ticks_msec\<class_Time_method_get_ticks_msec\>\`() \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`get_ticks_usec\<class_Time_method_get_ticks_usec\>\`() \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`get_time_dict_from_system\<class_Time_method_get_time_dict_from_system\>\`(utc: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`get_time_dict_from_unix_time\<class_Time_method_get_time_dict_from_unix_time\>\`(unix_time_val: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`           :ref:\`get_time_string_from_system\<class_Time_method_get_time_string_from_system\>\`(utc: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`String\<class_String\>\`           :ref:\`get_time_string_from_unix_time\<class_Time_method_get_time_string_from_unix_time\>\`(unix_time_val: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`get_time_zone_from_system\<class_Time_method_get_time_zone_from_system\>\`() \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`get_unix_time_from_datetime_dict\<class_Time_method_get_unix_time_from_datetime_dict\>\`(datetime: :ref:\`Dictionary\<class_Dictionary\>\`) \|const\|
  :ref:\`int\<class_int\>\`                 :ref:\`get_unix_time_from_datetime_string\<class_Time_method_get_unix_time_from_datetime_string\>\`(datetime: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`float\<class_float\>\`             :ref:\`get_unix_time_from_system\<class_Time_method_get_unix_time_from_system\>\`() \|const\|
  ----------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Month**: :ref:\`🔗\<enum_Time_Month\>\`

:ref:\`Month\<enum_Time_Month\>\` **MONTH_JANUARY** = `1`{.docutils
.literal}

The month of January, represented numerically as `01`{.docutils
.literal}.

:ref:\`Month\<enum_Time_Month\>\` **MONTH_FEBRUARY** = `2`{.docutils
.literal}

The month of February, represented numerically as `02`{.docutils
.literal}.

:ref:\`Month\<enum_Time_Month\>\` **MONTH_MARCH** = `3`{.docutils
.literal}

The month of March, represented numerically as `03`{.docutils .literal}.

:ref:\`Month\<enum_Time_Month\>\` **MONTH_APRIL** = `4`{.docutils
.literal}

The month of April, represented numerically as `04`{.docutils .literal}.

:ref:\`Month\<enum_Time_Month\>\` **MONTH_MAY** = `5`{.docutils
.literal}

The month of May, represented numerically as `05`{.docutils .literal}.

:ref:\`Month\<enum_Time_Month\>\` **MONTH_JUNE** = `6`{.docutils
.literal}

The month of June, represented numerically as `06`{.docutils .literal}.

:ref:\`Month\<enum_Time_Month\>\` **MONTH_JULY** = `7`{.docutils
.literal}

The month of July, represented numerically as `07`{.docutils .literal}.

:ref:\`Month\<enum_Time_Month\>\` **MONTH_AUGUST** = `8`{.docutils
.literal}

The month of August, represented numerically as `08`{.docutils
.literal}.

:ref:\`Month\<enum_Time_Month\>\` **MONTH_SEPTEMBER** = `9`{.docutils
.literal}

The month of September, represented numerically as `09`{.docutils
.literal}.

:ref:\`Month\<enum_Time_Month\>\` **MONTH_OCTOBER** = `10`{.docutils
.literal}

The month of October, represented numerically as `10`{.docutils
.literal}.

:ref:\`Month\<enum_Time_Month\>\` **MONTH_NOVEMBER** = `11`{.docutils
.literal}

The month of November, represented numerically as `11`{.docutils
.literal}.

:ref:\`Month\<enum_Time_Month\>\` **MONTH_DECEMBER** = `12`{.docutils
.literal}

The month of December, represented numerically as `12`{.docutils
.literal}.

------------------------------------------------------------------------

enum **Weekday**: :ref:\`🔗\<enum_Time_Weekday\>\`

:ref:\`Weekday\<enum_Time_Weekday\>\` **WEEKDAY_SUNDAY** = `0`{.docutils
.literal}

The day of the week Sunday, represented numerically as `0`{.docutils
.literal}.

:ref:\`Weekday\<enum_Time_Weekday\>\` **WEEKDAY_MONDAY** = `1`{.docutils
.literal}

The day of the week Monday, represented numerically as `1`{.docutils
.literal}.

:ref:\`Weekday\<enum_Time_Weekday\>\` **WEEKDAY_TUESDAY** =
`2`{.docutils .literal}

The day of the week Tuesday, represented numerically as `2`{.docutils
.literal}.

:ref:\`Weekday\<enum_Time_Weekday\>\` **WEEKDAY_WEDNESDAY** =
`3`{.docutils .literal}

The day of the week Wednesday, represented numerically as `3`{.docutils
.literal}.

:ref:\`Weekday\<enum_Time_Weekday\>\` **WEEKDAY_THURSDAY** =
`4`{.docutils .literal}

The day of the week Thursday, represented numerically as `4`{.docutils
.literal}.

:ref:\`Weekday\<enum_Time_Weekday\>\` **WEEKDAY_FRIDAY** = `5`{.docutils
.literal}

The day of the week Friday, represented numerically as `5`{.docutils
.literal}.

:ref:\`Weekday\<enum_Time_Weekday\>\` **WEEKDAY_SATURDAY** =
`6`{.docutils .literal}

The day of the week Saturday, represented numerically as `6`{.docutils
.literal}.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Dictionary\<class_Dictionary\>\`
**get_date_dict_from_system**(utc: :ref:\`bool\<class_bool\>\` = false)
\|const\| :ref:\`🔗\<class_Time_method_get_date_dict_from_system\>\`

Returns the current date as a dictionary of keys: `year`{.docutils
.literal}, `month`{.docutils .literal}, `day`{.docutils .literal}, and
`weekday`{.docutils .literal}.

The returned values are in the system\'s local time when `utc`{.docutils
.literal} is `false`{.docutils .literal}, otherwise they are in UTC.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**get_date_dict_from_unix_time**(unix_time_val:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Time_method_get_date_dict_from_unix_time\>\`

Converts the given Unix timestamp to a dictionary of keys:
`year`{.docutils .literal}, `month`{.docutils .literal}, `day`{.docutils
.literal}, and `weekday`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_date_string_from_system**(utc:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Time_method_get_date_string_from_system\>\`

Returns the current date as an ISO 8601 date string (YYYY-MM-DD).

The returned values are in the system\'s local time when `utc`{.docutils
.literal} is `false`{.docutils .literal}, otherwise they are in UTC.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**get_date_string_from_unix_time**(unix_time_val:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Time_method_get_date_string_from_unix_time\>\`

Converts the given Unix timestamp to an ISO 8601 date string
(YYYY-MM-DD).

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**get_datetime_dict_from_datetime_string**(datetime:
:ref:\`String\<class_String\>\`, weekday: :ref:\`bool\<class_bool\>\`)
\|const\|
:ref:\`🔗\<class_Time_method_get_datetime_dict_from_datetime_string\>\`

Converts the given ISO 8601 date and time string (YYYY-MM-DDTHH:MM:SS)
to a dictionary of keys: `year`{.docutils .literal}, `month`{.docutils
.literal}, `day`{.docutils .literal}, `weekday`{.docutils .literal},
`hour`{.docutils .literal}, `minute`{.docutils .literal}, and
`second`{.docutils .literal}.

If `weekday`{.docutils .literal} is `false`{.docutils .literal}, then
the `weekday`{.docutils .literal} entry is excluded (the calculation is
relatively expensive).

**Note:** Any decimal fraction in the time string will be ignored
silently.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**get_datetime_dict_from_system**(utc: :ref:\`bool\<class_bool\>\` =
false) \|const\|
:ref:\`🔗\<class_Time_method_get_datetime_dict_from_system\>\`

Returns the current date as a dictionary of keys: `year`{.docutils
.literal}, `month`{.docutils .literal}, `day`{.docutils .literal},
`weekday`{.docutils .literal}, `hour`{.docutils .literal},
`minute`{.docutils .literal}, `second`{.docutils .literal}, and
`dst`{.docutils .literal} (Daylight Savings Time).

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**get_datetime_dict_from_unix_time**(unix_time_val:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Time_method_get_datetime_dict_from_unix_time\>\`

Converts the given Unix timestamp to a dictionary of keys:
`year`{.docutils .literal}, `month`{.docutils .literal}, `day`{.docutils
.literal}, `weekday`{.docutils .literal}, `hour`{.docutils .literal},
`minute`{.docutils .literal}, and `second`{.docutils .literal}.

The returned Dictionary\'s values will be the same as the
:ref:\`get_datetime_dict_from_system()\<class_Time_method_get_datetime_dict_from_system\>\`
if the Unix timestamp is the current time, with the exception of
Daylight Savings Time as it cannot be determined from the epoch.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**get_datetime_string_from_datetime_dict**(datetime:
:ref:\`Dictionary\<class_Dictionary\>\`, use_space:
:ref:\`bool\<class_bool\>\`) \|const\|
:ref:\`🔗\<class_Time_method_get_datetime_string_from_datetime_dict\>\`

Converts the given dictionary of keys to an ISO 8601 date and time
string (YYYY-MM-DDTHH:MM:SS).

The given dictionary can be populated with the following keys:
`year`{.docutils .literal}, `month`{.docutils .literal}, `day`{.docutils
.literal}, `hour`{.docutils .literal}, `minute`{.docutils .literal}, and
`second`{.docutils .literal}. Any other entries (including
`dst`{.docutils .literal}) are ignored.

If the dictionary is empty, `0`{.docutils .literal} is returned. If some
keys are omitted, they default to the equivalent values for the Unix
epoch timestamp 0 (1970-01-01 at 00:00:00).

If `use_space`{.docutils .literal} is `true`{.docutils .literal}, the
date and time bits are separated by an empty space character instead of
the letter T.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_datetime_string_from_system**(utc:
:ref:\`bool\<class_bool\>\` = false, use_space:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Time_method_get_datetime_string_from_system\>\`

Returns the current date and time as an ISO 8601 date and time string
(YYYY-MM-DDTHH:MM:SS).

The returned values are in the system\'s local time when `utc`{.docutils
.literal} is `false`{.docutils .literal}, otherwise they are in UTC.

If `use_space`{.docutils .literal} is `true`{.docutils .literal}, the
date and time bits are separated by an empty space character instead of
the letter T.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**get_datetime_string_from_unix_time**(unix_time_val:
:ref:\`int\<class_int\>\`, use_space: :ref:\`bool\<class_bool\>\` =
false) \|const\|
:ref:\`🔗\<class_Time_method_get_datetime_string_from_unix_time\>\`

Converts the given Unix timestamp to an ISO 8601 date and time string
(YYYY-MM-DDTHH:MM:SS).

If `use_space`{.docutils .literal} is `true`{.docutils .literal}, the
date and time bits are separated by an empty space character instead of
the letter T.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**get_offset_string_from_offset_minutes**(offset_minutes:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Time_method_get_offset_string_from_offset_minutes\>\`

Converts the given timezone offset in minutes to a timezone offset
string. For example, -480 returns \"-08:00\", 345 returns \"+05:45\",
and 0 returns \"+00:00\".

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_ticks_msec**() \|const\|
:ref:\`🔗\<class_Time_method_get_ticks_msec\>\`

Returns the amount of time passed in milliseconds since the engine
started.

Will always be positive or 0 and uses a 64-bit value (it will wrap after
roughly 500 million years).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_ticks_usec**() \|const\|
:ref:\`🔗\<class_Time_method_get_ticks_usec\>\`

Returns the amount of time passed in microseconds since the engine
started.

Will always be positive or 0 and uses a 64-bit value (it will wrap after
roughly half a million years).

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**get_time_dict_from_system**(utc: :ref:\`bool\<class_bool\>\` = false)
\|const\| :ref:\`🔗\<class_Time_method_get_time_dict_from_system\>\`

Returns the current time as a dictionary of keys: `hour`{.docutils
.literal}, `minute`{.docutils .literal}, and `second`{.docutils
.literal}.

The returned values are in the system\'s local time when `utc`{.docutils
.literal} is `false`{.docutils .literal}, otherwise they are in UTC.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**get_time_dict_from_unix_time**(unix_time_val:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Time_method_get_time_dict_from_unix_time\>\`

Converts the given time to a dictionary of keys: `hour`{.docutils
.literal}, `minute`{.docutils .literal}, and `second`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_time_string_from_system**(utc:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Time_method_get_time_string_from_system\>\`

Returns the current time as an ISO 8601 time string (HH:MM:SS).

The returned values are in the system\'s local time when `utc`{.docutils
.literal} is `false`{.docutils .literal}, otherwise they are in UTC.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**get_time_string_from_unix_time**(unix_time_val:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Time_method_get_time_string_from_unix_time\>\`

Converts the given Unix timestamp to an ISO 8601 time string (HH:MM:SS).

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **get_time_zone_from_system**()
\|const\| :ref:\`🔗\<class_Time_method_get_time_zone_from_system\>\`

Returns the current time zone as a dictionary of keys: `bias`{.docutils
.literal} and `name`{.docutils .literal}.

- `bias`{.docutils .literal} is the offset from UTC in minutes, since
  not all time zones are multiples of an hour from UTC.
- `name`{.docutils .literal} is the localized name of the time zone,
  according to the OS locale settings of the current user.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_unix_time_from_datetime_dict**(datetime:
:ref:\`Dictionary\<class_Dictionary\>\`) \|const\|
:ref:\`🔗\<class_Time_method_get_unix_time_from_datetime_dict\>\`

Converts a dictionary of time values to a Unix timestamp.

The given dictionary can be populated with the following keys:
`year`{.docutils .literal}, `month`{.docutils .literal}, `day`{.docutils
.literal}, `hour`{.docutils .literal}, `minute`{.docutils .literal}, and
`second`{.docutils .literal}. Any other entries (including
`dst`{.docutils .literal}) are ignored.

If the dictionary is empty, `0`{.docutils .literal} is returned. If some
keys are omitted, they default to the equivalent values for the Unix
epoch timestamp 0 (1970-01-01 at 00:00:00).

You can pass the output from
:ref:\`get_datetime_dict_from_unix_time()\<class_Time_method_get_datetime_dict_from_unix_time\>\`
directly into this function and get the same as what was put in.

**Note:** Unix timestamps are often in UTC. This method does not do any
timezone conversion, so the timestamp will be in the same timezone as
the given datetime dictionary.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**get_unix_time_from_datetime_string**(datetime:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_Time_method_get_unix_time_from_datetime_string\>\`

Converts the given ISO 8601 date and/or time string to a Unix timestamp.
The string can contain a date only, a time only, or both.

**Note:** Unix timestamps are often in UTC. This method does not do any
timezone conversion, so the timestamp will be in the same timezone as
the given datetime string.

**Note:** Any decimal fraction in the time string will be ignored
silently.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_unix_time_from_system**() \|const\|
:ref:\`🔗\<class_Time_method_get_unix_time_from_system\>\`

Returns the current Unix timestamp in seconds based on the system time
in UTC. This method is implemented by the operating system and always
returns the time in UTC. The Unix timestamp is the number of seconds
passed since 1970-01-01 at 00:00:00, the [Unix
epoch](https://en.wikipedia.org/wiki/Unix_time){.reference .external}.

**Note:** Unlike other methods that use integer timestamps, this method
returns the timestamp as a :ref:\`float\<class_float\>\` for sub-second
precision.
:::
:::::::
::::::::
