| backend                 | frontend      |     Page  | Store               |   Redux                 |
|-------------------------|---------------|-----------|---------------------|-------------------------| 
|                         | /             | Splash    |                     |                         | 
| /api/users/login        | /login        |           |                     |                         |
| /api/users/register     | /signup       |           |                     |                         |
| /api/trips GET (index)  | /trips        |           |                     |                         |
| /api/trips POST (create)|               |           |                     |                         |
| /api/trips/:id GET (show) | /trips/show |           |                     |  when click on a trip   |
| /api/trips/author/:userId (GET) (shows trips user is author of) |    |  | |                         |
| /api/trips/user/:userId (GET) (shows trips user is collaborator of) | | | |                         |
|                         | /profile      |           |                     |                         |
| /api/trips/user/${id}   |               |           |                     |                         |
|                         | /about        |           |                     |                         |
|                         |               |           |                     |                         |
|                         |               |           |                     |                         |
|                         |               |           |                     |                         |
|                         |               |           |                     |                         |
|                         |               |           |                     |                         |
| /api/tweets             | /tweets       |           | fetchTweets         | all possible tweets     |
| /api/tweets/user/userid | /profile      |           | fetchUserTweets     | tweets of loggedin user |
| /api/tweets             | /tweets/new   |           | fetchTweets         | all possible tweets     |
| /api/tweets/tweetid     |               |           |                     | backend shows one tweet info |

