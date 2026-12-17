# zellercongruenceforjuliancalendar.github.io

# Julian Calendar Calculator

A simple HTML website that calculates the day of the week using Zeller's Congruence for the Julian Calendar.

## Features
- Enter day, month, and year.
- Calculate the day of the week.
- Uses Julian Zeller's Congruence.
- Displays the mathematical solution step by step.
- Validates dates, including Julian leap years.

## Formula

h = (q + floor(13(m+1)/5) + K + floor(K/4) + 5 - 2J) mod 7

## Day Mapping

| h | Day |
|---|---|
| 0 | Saturday |
| 1 | Sunday |
| 2 | Monday |
| 3 | Tuesday |
| 4 | Wednesday |
| 5 | Thursday |
| 6 | Friday |

## Technologies Used
- HTML
- CSS
- JavaScript

## How to Run
1. Copy the HTML code.
2. Save it as `index.html`.
3. Open the file in a web browser.
4. Enter a date and click Calculate Day.
