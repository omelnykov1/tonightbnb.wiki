# User

|  column name  | data type |           details         |
|:-------------:|:---------:|:-------------------------:|
|       id      |  integer  |   not null/ primary key   |
|      name     |   string  |          not null         |
|     email     |  string   | not null/ indexed/ unique |
| session_token |   string  | not null/ indexed/ unique |
|   created_at  |  datetime |          not null         |
|   updated_at  |  datetime |          not nul          |

* index on _email_, unique: true
* index on _session_token_, unique:true

# Spots 

| column name | data type |           details         |
|:-----------:|:---------:|:-------------------------:|
|      id     |  integer  |   not null/ primary key   |
|  spot_name  |   string  |          not null         |
|    price    |   float   |          not null         |
| description |    text   |          not null         |
|   address   |  string   |          not null         |
|     city    |   string  |          not null         |
|   country   |   string  |          not null         |
|   longitude   |   float  |          not null         |
|   latitude   |   float  |          not null         |
|   host_id   |  integer  | not null/ indexed/ foreign key |
|  created_at |  datetime |          not null         |
|  updated_at |  datetime |          not null         |

* _host_id_ references _users(hosts)_
* index on _host_id_ unique:true

# Bookings

|   column name  | data type |             details            |
|:--------------:|:---------:|:------------------------------:|
|       id       |  integer  |      not null/ primary key     |
|  check_in_date |  datetime |            not null            |
| check_out_date |  datetime |            not null            |
|   num_guests   |  integer  |            not null            |
|    guest_id    |  integer  | not null/ indexed/ foreign key |
|     spot_id    |  integer  | not null/ indexed/ foreign key |
|   created_at   |  datetime |            not null            |
|   updated_at   |  datetime |            not null            |

* _guest_id_ references _user(guest)_
* _spot_id_ references _spot_ 
* index on _guest_id_, unique:true
* index on _spot_id_, unique:true

# Reviews

| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
|      id     |  integer  |      not null/ primary key     |
|     body    |    text   |            not null            |
|    rating   |  integer  |            not null            |
|   guest_id  |  integer  | not null/ indexed/ foreign key |
|   spot_id   |  integer  | not null/ indexed/ foreign key |
|  created_at |  datetime |            not null            |
|  updated_at |  datetime |            not null            |

* _guest_id_ references _user(guest)_
* _spot_id_ references _spot_ 
* index on _guest_id_, unique:true
* index on _spot_id_, unique:true