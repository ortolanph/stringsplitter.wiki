# THIS PAGE IS UNDER CONSTRUCTION

### Dates

#### Date

Without format:

```java
String data = "157374145700014/11/2019 14:24:17"

DateSplit dateSplit = DateSplit.fromLong(0, 13);

Date dateRecorded = dateSplit.split(data);

```
With format:

```java
String data = "157374145700014/11/2019 14:24:17"

SimpleDateFormat format = new SimpleDateFormat("dd/MM/yyyy HH:mm:ss");

DateSplit dateSplit = DateSplit.fromFormatted(13, format);

Date dateRecorded = dateSplit.split(data);

```

#### Calendar

Without format:

```java
String data = "157374145700014/11/2019 14:24:17"

CalendarSplit dateSplit = CalendarSplit.fromLong(0, 13);

Date dateRecorded = dateSplit.split(data);

```
With format:

```java
String data = "157374145700014/11/2019 14:24:17"

SimpleDateFormat format = new SimpleDateFormat("dd/MM/yyyy HH:mm:ss");

CalendarSplit dateSplit = CalendarSplit.fromFormatted(13, format);

Date dateRecorded = dateSplit.split(data);

```

#### LocalDate

Using the default format:

```java
String data = "14/12/19771977-12-14"

LocalDateSplit localDateSplit = LocalDateSplit.newLocalDateSplit(10);

LocalDate dateRecorded = localDateSplit.split(data);

```

Using a `DateTimeFormatter`:

```java
String data = "14/12/19771977-12-14"

DateTimeFormatter format = new DateTimeFormatterBuilder()
            .appendValue(ChronoField.DAY_OF_MONTH, 2)
            .appendLiteral('/')
            .appendValue((ChronoField.MONTH_OF_YEAR), 2)
            .appendLiteral('/')
            .appendValue(ChronoField.YEAR, 2, 4, SignStyle.NEVER)
            .toFormatter();

LocalDateSplit localDateSplit = LocalDateSplit.fromFormatted(0, 10, format).split(data);

LocalDate dateRecorded = localDateSplit.split(data);

```

#### LocalTime

Using the default format:

```java
String data = "01:56:35 PM00:40:00.12"

LocalTimeSplit localTimeSplit = LocalTimeSplit.newLocalTimeSplit(11);

LocalTime timeRecorded = localTimeSplit.split(data);

```

Using a `DateTimeFormatter`:

```java
String data = "01:56:35 PM00:40:00.12"

DateTimeFormatter format = DateTimeFormatter.ofPattern("hh:mm:ss a");

LocalTimeSplit localTimeSplit = LocalTimeSplit.fromFormatted(0, 11, format);

LocalTime timeRecorded = localTimeSplit.split(data);

```

#### LocalDateTime

Using the default format:

```java
String data = "Thursday, 14 November 2019, 11:172019-11-14T11:17:39.049"

LocalDateTimeSplit localDateTimeSplit = LocalDateTimeSplit.newLocalDateTimeSplit(33);

LocalDateTime timestampRecorded = LocalDateTimeSplit.split(data);

```

Using a `DateTimeFormatter`:

```java
String data = "Thursday, 14 November 2019, 11:172019-11-14T11:17:39.049"

DateTimeFormatter format = DateTimeFormatter.ofPattern("EEEE, dd MMMM yyyy, HH:mm");

LocalDateTimeSplit localDateTimeSplit = LocalDateTimeSplit.newLocalDateTimeSplit(0, 33, format);

LocalDateTime timestampRecorded = LocalDateTimeSplit.split(data);

```
