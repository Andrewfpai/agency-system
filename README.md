# Agency System

A web app that helps a travel agency see which passengers need online check-in, and who is responsible for each one.

**Status:** planning. There is a clickable preview, but the real app has not been built yet.

## The problem

Staff check passengers in by hand on each airline's website. Every airline opens and closes check-in at a different time, so it is easy to lose track of whose turn it is.

## First version

- Bookings with several passengers and several flights
- A dashboard that shows who to check in now, with the closest deadline first
- A separate status for each passenger: checked in, boarding pass sent, or must check in at the airport
- A Missed list for flights that left before everything was finished, kept until someone writes what happened
- A person in charge (*penanggung jawab*, PJ) for every booking
- One email before closing time, listing what must be done tonight and what can wait
- An Activity page, for the admin only, that shows who clicked what and when

## Preview

Download `preview/index.html` and open it in a browser. All passengers, phone numbers and booking codes in it are made up. Nothing is saved, and no email is sent. The airline check-in hours are examples and have not been confirmed.

## Planned technology

Java, Spring Boot and PostgreSQL.

## Privacy

This repository is public. Real customer data, office recordings, exports, backups and passwords must never be committed.
