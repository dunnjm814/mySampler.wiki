# Database Schema for mySampler
![image](https://user-images.githubusercontent.com/71041585/109723577-7fc0f000-7b6b-11eb-9b6e-0df2582b135e.png)

### Users
| Column Name | Data Type | Constraints      |
|-------------|-----------|------------------|
| `id`          | int       | pk               |
| `user_name`   | varchar   | not null, unique |
| `email`       | varchar   | not null, unique |
| `hashpass`    | varchar   | not null, unique |
| `name`        | varchar   | not null         |
| `profile_pic` | varchar   |                  |
| `bio`         | text      |                  |
|`website`      | varchar    | unique          |

### Sampler
| Column Name | Data Type | Constraints      |
|-------------|-----------|------------------|
| `id`        | int       | pk               |
| `userId`     | int      | not null, foreign Key |
| `sampleOne` | varchar   |                  |
| `sampleTwo` | varchar   |                  |
| `sampleThree` | varchar   |                  |
| `sampleFour` | varchar   |                  |
| `sampleFive` | varchar   |                  |
| `sampleSix` | varchar   |                  |
| `sampleSeven` | varchar   |                  |
| `sampleEight` | varchar   |                  |
| `seqDataId` | int   |  not null, foreign Key   |
| `private`   | boolean    | not null          |
* column `userId` references User.id from Users table
* column `seqDataId` references SeqData.id from SeqData table

### SeqData
| Column Name | Data Type | Constraints      |
|-------------|-----------|------------------|
| `id`        | int       | pk               |
| `sequence`  | varchar   |                  |

### UserSeq
| Column Name | Data Type | Constraints      |
|-------------|-----------|------------------|
| `id`        | int       | pk               |
| `userId`    | int       | not null, foreign key |
| `seqDataId`   | int       | not null, foreign key |

* column `userId` references User.id from Users table.
* column `seqDataId` references SeqData.id from SeqData table.

### Friend
| Column Name | Data Type | Constraints      |
|-------------|-----------|------------------|
| `id`        | int       | pk               |
| `userId`    | int       | not null, foreign key |
| `friendId`  | int       | not null, foreign key |
* Both `userId` and `friendId` refer to different instances of User.id.

### Chat
| Column Name | Data Type | Constraints      |
|-------------|-----------|------------------|
| `id`        | int       | pk               |
| `userId`    | int       | not null, foreign key |
| `friendId`  | int       | not null, foreign key |
* Both `userId` and `friendId` refer to different instances of User.id.
* The primary purpose of this table is to ensure mutual follow before allowing chat option, and to 'house' messages between a single pair of mutual friends.

### Message 
### Chat
| Column Name | Data Type | Constraints      |
|-------------|-----------|------------------|
| `id`        | int       | pk               |
| `chatId`    | int       | not null, foreign key|
| `message`   | text       |                   |
| `read`      | boolean   |                    |
| `senderId`    | int       | not null, foreign key |
| `recieverId`  | int       | not null, foreign key |
* Column `chatId` refers to Chat.id from Chats table.
* Both `senderId` and `recieverId` refer to different instances of User.id.


