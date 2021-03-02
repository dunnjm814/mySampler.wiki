# Database Schema for mySampler
![image](https://user-images.githubusercontent.com/71041585/109715816-54390800-7b61-11eb-963a-8a0116497c31.png)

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
| `userId`     | int      | not null, foreignKey |
| `sampleOne` | varchar   |                  |
| `sampleTwo` | varchar   |                  |
| `sampleThree` | varchar   |                  |
| `sampleFour` | varchar   |                  |
| `sampleFive` | varchar   |                  |
| `sampleSix` | varchar   |                  |
| `sampleSeven` | varchar   |                  |
| `sampleEight` | varchar   |                  |
| `seqDataId` | int   |  not null, foreignKey   |
| `private`   | boolean    | not null          |
* column `userId` references User.id from Users table
* column `seqDataId` references SeqData.id from SeqData table