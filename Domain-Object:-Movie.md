**Domain Object: Movie**

1. Movie is the primary domain object of this project. A movie is supposed to be created by a registered host. One host can create any number of movies.
2. To create this domain object, a host needs to give the IMDB ID of a given movie he/she would like to host. All the details of the given movie are fetched using the OMDB developer API.
3. Once the details are fetched, essential details of the move are stored and showed as tiles on the home page. These details include: title, languages, genres, and cast of the movie.
4. A movie tile contains the poster of the movie as well.
5. This movie would be later screened/viewed by critics/participants respectively.
6. A movie is related to other domain objects like: application, review, screening

