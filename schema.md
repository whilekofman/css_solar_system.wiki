# Postgres Database Schema

## `stars`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `name`            |  string   | not null                  |
| `facts`           |  text[]   | not null                  |
| `mass`            |  float    | not null                  |
| `temperature`     |  integer  | not null                  |

- `has_many planets`

## `planets`

| column name           | data type | details                        |
| :--------------------- | :-------: | :----------------------------- |
| `id`                  |  integer  | not null, primary key          |
| `name`                |  string   | not null                       |
| `num_of_moons`        |  integer  | not null                       |
| `diameter`            |  integer  | not null                       |
| `distance_from_sun`   |  float    | not null                       |
| `velocity`            |  float    | not null                       |
| `rotational_velocity` |  float    | not null                       |
| `eccentricity`        |  float    | not null                       |
| `planetary_year`      |  float    | not null                       |
| `rotation_period`     |  float    | not null                       |
| `mean_orbital_velocity` | float  | not null                        |
| `solid`               |  boolean  | not null                       |
| `facts`               |  text[]   | not null                       |
| `star_id`      |  integer  | not null, indexed, foreign key |
| `temperature`     |  integer  | not null                  |

- `has_many moons`
- `belongs_to stars`
- `star_id` references `stars`

## `moons`

| column name      | data type | details                        |
| :-----------     | :-------: | :----------------------------- |
| `id`             |  integer  | not null, primary key          |
| `name`           |  string   | not null                       |
| `diameter`       |  integer  | not null                       |
| `distance_from_planet` | float | not null                      |
| `facts`          |  text[]   | not null                       |
| `velocity`            |  float    | not null                       |
| `rotational_velocity` |  float    | not null                       |
| `eccentricity`        |  float    | not null                       |
| `orbital_period`      |  float    | not null                       |
| `rotation_period`     |  float    | not null                       |
| `mean_orbital_velocity` | float  | not null                        |
| `temperature`     |  integer  | not null                  |
| `planet_id`      |  integer  | not null, indexed, foreign key |

- `belongs_to planets`
- `planet_id` references `planets`