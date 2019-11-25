### Table

#### User : Snug를 사용하는 사용자

|필드명|타입|allow null|
|---|---|---|
|id|int|X|
|email|varchar(45)|X|
|password|varchar(45)|X|
|createdAt|datetime|X|
|updatedAt|datetime|X|
|deletedAt|datetime|O|

#### Profile : Snug 속 사용자를 나타내는 프로필

|필드명|타입|allow null|
|---|---|---|
|id|int|X|
|name|varchar(45)|X|
|status|varchar(45)|X|
|thumbnail|varchar(45)|O|
|description|varchar(45)|O|
|role|varchar(45)|X|
|createdAt|datetime|X|
|updatedAt|datetime|X|
|deletedAt|datetime|O|

#### Snug : Snug를 나타내는 Entity

|필드명|타입|allow null|
|---|---|---|
|id|int|X|
|name|varchar(45)|X|
|thumbnail|varchar(45)|O|
|description|varchar(45)|O|
|createdAt|datetime|X|
|updatedAt|datetime|X|
|deletedAt|datetime|O|

#### Room : Room를 나타내는 Entity

|필드명|타입|allow null|
|---|---|---|
|id|int|X|
|description|varchar(45)|O|
|isPrivate|tinyint(1)|X|
|isChannel|tinyint(1)|X|
|createdAt|datetime|X|
|updatedAt|datetime|X|
|deletedAt|datetime|O|

#### Post : Room를 나타내는 Entity

|필드명|타입|allow null|
|---|---|---|
|id|int|X|
|contents|varchar(45)|O|
|imgSrc|varchar(45)|O|
|createdAt|datetime|X|
|updatedAt|datetime|X|
|deletedAt|datetime|O|
