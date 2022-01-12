## Users
| column name    | data type   | detail                |
|----------------|-------------|-----------------------| 
| id             | integer     | not null, primary key |    
| userName       | varchar(30) | not null, unique      |        
| email          | varchar(256)| not null, unique      |
| profileImgUrl  | varchar     |                       |
| hashedPassword | varchar     | not null              | 

## Spots
| column name      | data type    | detail                          |
|------------------|--------------|---------------------------------| 
| id               | integer      | not null, primary key           |    
| hostId           | integer      | not null, references Users      |        
| title            | varchar(150) | not null                        |
| description      | varchar(500) | not null                        |
| price            | decimal      | not null                        |   
| address          | varchar(150) | not null                        |
| city             | varchar(100) | not null                        |  
| state            | varchar(50)  |                                 |
| zipCode          | varchar(25)  | not null                        |
| country          | varchar(100) | not null                        | 
| bedrooms         | integer      | not null                        |
| bathrooms        | integer      | not null                        |        
| lat              | decimal      |                                 |
| lng              | decimal      |                                 |  

## Reviews
| column name    | data type   | detail                      |
|----------------|-------------|-----------------------------| 
| id             | integer     | not null, primary key       |    
| userId         | integer     | not null, references Users  |        
| spotId         | integer     | not null, references Spots  |
| review         | varchar(500)| not null                    |
| starRating     | decimal     | not null                    |

## Bookings
| column name    | data type   | detail                      |
|----------------|-------------|-----------------------------| 
| id             | integer     | not null, primary key       |    
| userId         | integer     | not null, references Users  |        
| spotId         | integer     | not null, references Spots  |
| startDate      | date        | not null                    |
| endDate        | date        | not null                    |

## Images
| column name    | data type   | detail                      |
|----------------|-------------|-----------------------------| 
| id             | integer     | not null, primary key       |    
| spotId         | integer     | not null, references Spots  |
| imageUrl       | varchar     |                             | 
  
