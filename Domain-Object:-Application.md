**Domain Object: Application**

1. Application is a domain object that acts as a bridge between other domain objects. "Movie" can be considered as it's parent object.
2. An application can be created by either a participant or a critic. A participant creates it for accepted to view a movie screening. A mentor creates it for being permitted as a critic for a given movie.
3. One user can send only one application per movie, and the application goes to pending state once it is created.
4. The host of the movie to which the application was sent, can decide to whether accept or reject the application.
5. This application status can be viewed on the movie details page once the host confirms the status. Until then, it shows the application is still pending.
6. Once the application is accepted by a host, a critic can start creating screenings for the movie, and a participant can view the screening details. Also, they can give any number of reviews to the movie.
