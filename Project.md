MovieReviews


Problem Statement:
Movies are a part of everyone's life. Movies have profound effect on the younger generations and also shape the new society. Thus, movies should be critiqued and discussed to let the movie makers now what is wrong the with the movie and what is right.


Proposed Solution:
Having a city level platform would enable people to connect with each other & critique and discuss movies which would in turn help movie makers make better movies. Moreover, crtiques from the industry around the city can come and participate.


Domain Objects:
1.movie: The movie consists of details like cast, genre etc
2.comment: users can comment on the movie
3.Screening: each critique event is a domain object, users can attend this event.
4.Application: participant or critic can post an application to attend screening or conduct screenings respectively

Potentional Users:
1.Host: who will add the movie to the database and write is initial review
2.critic: Who will hold and event to arrange a debate on a movie:
3.pariticpant: who will attend the event to participate in the debate

Host can add a movie. Critque can host an event, accept and decline invitations for the event, add other people as friends. Pariticipant can request to attend an event, write comments on movies and add other people as friends. Every user can be friends with each other, audience attend the event which critique hosts. Host is related with movie and comment doamin objects, he will add a movie and moderate the comments. critic is related with movie and event domain objects, he will add events to the movie and accept or decline requests. Pariticipants are related to event and comment objects, pariticipants attend event and add comments to the movie. Movie is related with comments and screenings as movie has comments and screeings. 


