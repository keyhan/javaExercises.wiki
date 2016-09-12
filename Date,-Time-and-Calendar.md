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
d1 = d1.plusDays(13); //becomes 1974-07-10
d1 = d1.plusWeeks(1); // 1974-07-17
d1 = d1.plusMonths(1); // 1974-08-17
d1 = d1.plusYear(10); // 1984-08-17
d1 = d1.minusYear(10); // 1974-08-17
d1 = d1.minusMonths(10); // 1974-07-17
d1 = d1.minusWeeks(1); // 1974-07-10
d1 = d1.minusDays(13); //becomes 1974-06-27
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


#Period
enables to jump in a period of time
```java
LocalDate dx = LocalDate.of(1999,1,1);
Period period = Period.ofMonths(1);
dx = dx.minus(period); // You get 1998,12,1

Period period2 = Period.of(3,1,2); Every 3 years, 1 month and 2 weeks
```