Welcome to the videogames wiki!

Cette application vise à créer un outil permettant de réaliser une API en REST


Structure de Jeux Video
ID - UUID
ID_User - UUID
Title - string
Description - string
Images - []string
Status - int
Category - int
CreationDate - time.Time
DeleteDate - time.Time

Struct User
ID - UUID
UserName - string
Email - srting
Password - string // Hashed
FirstName - string
LastName  - string
DateOfBirth - time.Time
CreateDate - time.Time
DeleteDate - time.Time


Liste Endpoints

Create User
POST /users/
GET /users/
GET /users/{:uuid}

POST /users/login

Update User
PATCH /users/{:UUID}
PUT /users/{UUID}

Delete User
DELET /users/{UUID}

Create Video Game
POST /videogame/
GET /videogame/
GET /videogame/{:uuid}

Update Video Game
PATCH /videogame/{:UUID}
PUT /videogame/{UUID}

Delete Video Game
DELET /videogame/{UUID}
