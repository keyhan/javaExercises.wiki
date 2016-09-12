# LocalDateTime
This class contains Date and time.
```java
LocalDateTime.now(); //Returns something like 2016-09-12T13:58:13.101 if that is the time and date for when the call was made.
LocalDateTime dt1 = new LocalDateTime(d2,t2);// Look below for explonation of t2 and d2
```

# LocalDate
This class contains local Date.
```java
LocalDate.now(); //Returns something like 2016-09-12 if that is the date for when the call was made.
LocalDate d1 = LocalDate.of(1974,Month.June,27); //Set date
LocalDate d2 = LocalDate.of(1974,6,27); //Set date
return (d1.equals(d2));// True
```

# LocalTime
This class contains local time.
```java
LocalDateTime.now(); //Returns something like 13:58:13.101 if that is the time for when the call was made.
LocalTime t1 = LocalTime.of(13,20);
LocalTime t2 = LocalTime.of(13,20,45);
LocalTime t3 = LocalTime.of(13,20,45,145);
```

#ZonedDateTime
If working with multiple time zones Use the ZonedDateTime class

#DateTimeException
When working with Date and Time APIs, if a bad format time or date given while constructing, then this exception will be thrown.