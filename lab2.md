# lab 2 task 2

## аналитика и гипотеза

цель: оптимизировать распределение самолетов по маршрутам, опираясь на характеристики самолета

каждая модель самолета имеет характеристику дальности полета (range)
```sql
select range from aircrafts;
```
также у нас есть координаты каждого аэропорта, т.е. долгота и широта
```sql
select coordinates from airports_data;
```
значит, можно посчитать расстояние от одного города до другого. я использовала формулу Хаверсина (https://www.geeksforgeeks.org/dsa/haversine-formula-to-find-distance-between-two-points-on-a-sphere/)
вычисление:
```sql
2*6371*ASIN(
    SQRT(
        POWER(SIN(RADIANS(a2.coordinates[1]-a1.coordinates[1])/2), 2)+
        COS(RADIANS(a1.coordinates[1]))*COS(RADIANS(a2.coordinates[1]))*
        POWER(SIN(RADIANS(a2.coordinates[0]-a1.coordinates[0])/2), 2)
    )
)
```
a1.coordinates[1] и a2.coordinates[1] - широты аэропортов отправления и прибытия соответственно;
a1.coordinates[0] и a2.coordinates[0] - долгота ..

введу обозначения для следующегго объяснения:
- range.current - дальность полета текущего самолет
- range.recommend - дальнось полета оптимального самолета
- distance - расстояине между двумя пунктами

**моя гипотеза**: дальность полета ~(пропорциональна) стоимости обслуживания самолета. значит

имея дальность полета конкретного самолета и расстояние между двумя пункатми, я хочу оптимизировать параметр |range.current - distance|, т.к. самолеты с большей дальностью полета расходуют больше топлива (также, возможно, у них более сложная конструкция, т.к. поддерживаются длинные расстояния), а значит они более затратны. таким образом, я хочу найти для каждого самолета (рейса) оптимальный самолет, у которого (range.recommend < range.current & range.recommend > distance & range.recommend=min(среди всех таких)). параллельно с этим я учитываю, чтобы в оптимальном варианте самолета сохранились все классы обслуживания (fare_conditions), количество мест каждого класса обслуживания было >= чем в текущем варианте.

из википедии об экономии топлива в самолетах (https://en.wikipedia.org/wiki/Fuel_economy_in_aircraft?utm_source=chatgpt.com):
"For long-haul flights, the airplane needs to carry additional fuel, **leading to higher fuel consumption**."

## подготовка к решению

1. сначала проверю, что для всех самолетов range>distance (т.е. наличие некорректные значения):
```sql
WITH flight_distances AS (
  SELECT
    f.flight_id,
    f.flight_no,
    a1.coordinates AS departure_coords,
    a2.coordinates AS arrival_coords,
    ac.range AS aircraft_range,
    ROUND(
      2*6371*ASIN(
        SQRT(
          POWER(SIN(RADIANS(a2.coordinates[1]-a1.coordinates[1])/2), 2) +
          COS(RADIANS(a1.coordinates[1]))*COS(RADIANS(a2.coordinates[1]))*
          POWER(SIN(RADIANS(a2.coordinates[0]-a1.coordinates[0])/2), 2)
        )
      )::numeric, 1
    ) AS distance_km
  FROM flights f
  JOIN airports_data a1 ON f.departure_airport=a1.airport_code
  JOIN airports_data a2 ON f.arrival_airport=a2.airport_code
  JOIN aircrafts_data ac ON f.aircraft_code=ac.aircraft_code
)
SELECT
  fd.flight_id,
  fd.flight_no,
  fd.departure_coords,
  fd.arrival_coords,
  fd.aircraft_range,
  fd.distance_km
FROM flight_distances fd
WHERE fd.aircraft_range<fd.distance_km
ORDER BY fd.flight_id;

(0 rows)
```
что я делаю:
1) создаю cte flight_distances, чтобы потом фильтровать по расстоянию
2) в slect выбираю идентификатор рейса, номер рейса, координаты аэропотра вылета и прибытия, дальность полета
3) считаю расстояние по формуле (выше описала), сохраняю результаты в атрибут distance_km
4) join'ами объединяю flights с аэропортами вылета и прибытия, чтобы получить координаты; также объединяю flights с aircrafts_data, чтобы получить дальности полета
5) далее, используя написанный cte, в select'е выбираю нужные атрибуты и фильтрую рейсы, где самолет не может долететь до аэропорта прибытия, и сортирую по идентификатору рейса

таких рейсов нет, супер

## решение

```sql
WITH seat_counts AS (
  SELECT 
  aircraft_code, fare_conditions, COUNT(*)::int AS seats_per_class 
  FROM seats
  GROUP BY aircraft_code, fare_conditions
),

seat_summary AS (
  SELECT
    aircraft_code,
    SUM(seats_per_class)::int AS total_seats,
    jsonb_agg(
      jsonb_build_object('class', fare_conditions, 'seats', seats_per_class)
      ORDER BY fare_conditions
    ) AS seats_by_class
  FROM seat_counts
  GROUP BY aircraft_code
),

flight_distance AS (
  SELECT
    f.flight_id,
    ROUND(
      2*6371*ASIN(
        SQRT(
          POWER(SIN(RADIANS(a2.coordinates[1]-a1.coordinates[1])/2), 2) +
          COS(RADIANS(a1.coordinates[1]))*COS(RADIANS(a2.coordinates[1]))*
          POWER(SIN(RADIANS(a2.coordinates[0]-a1.coordinates[0])/2), 2)
        )
      )::numeric, 1
    ) AS distance_km
  FROM flights f
  JOIN airports_data a1 ON f.departure_airport=a1.airport_code
  JOIN airports_data a2 ON f.arrival_airport=a2.airport_code
),

flight_info AS (
  SELECT
    f.flight_id,
    f.flight_no,
    f.departure_airport,
    f.arrival_airport,
    COUNT(bp.seat_no) AS booked_seats,
    fd.distance_km,
    f.aircraft_code AS current_aircraft_code,
    a.model->>'ru' AS current_aircraft_model,
    COALESCE(ss_current.total_seats, 0) AS current_total_seats,
    a.range AS current_max_range,
    dep.city->>'ru' AS departure_city,
    arr.city->>'ru' AS arrival_city
  FROM flights f
  LEFT JOIN boarding_passes bp ON bp.flight_id=f.flight_id
  JOIN aircrafts_data a ON a.aircraft_code=f.aircraft_code
  LEFT JOIN seat_summary ss_current ON ss_current.aircraft_code=f.aircraft_code
  JOIN airports_data dep ON f.departure_airport=dep.airport_code
  JOIN airports_data arr ON f.arrival_airport=arr.airport_code
  JOIN flight_distance fd ON fd.flight_id=f.flight_id
  GROUP BY
    f.flight_id, f.flight_no, f.departure_airport, f.arrival_airport, fd.distance_km, f.aircraft_code, a.model, ss_current.total_seats, a.range, dep.city, arr.city
)

SELECT
  fi.flight_id,
  fi.flight_no,
  fi.departure_city,
  fi.arrival_city,
  fi.booked_seats,
  fi.distance_km,
  fi.current_aircraft_code,
  fi.current_aircraft_model,
  fi.current_total_seats,
  fi.current_max_range,
  cs.seats_by_class AS current_seats_by_class,
  ra.aircraft_code AS recommended_aircraft_code,
  ra.model->>'ru' AS recommended_aircraft_model,
  rs.total_seats AS recommended_total_seats,
  ra.range AS recommended_max_range,
  rs.seats_by_class AS recommended_seats_by_class
FROM flight_info fi
LEFT JOIN LATERAL (
  SELECT a2.*
  FROM aircrafts_data a2
  JOIN seat_summary s2 ON s2.aircraft_code=a2.aircraft_code
  WHERE
    a2.range>fi.distance_km
    AND a2.range <= fi.current_max_range
    AND s2.total_seats>=COALESCE(fi.current_total_seats, 0)
    AND NOT EXISTS (
      SELECT 1
      FROM seat_counts curr
      WHERE curr.aircraft_code=fi.current_aircraft_code
      AND NOT EXISTS (
        SELECT 1
        FROM seat_counts nc
        WHERE nc.aircraft_code=a2.aircraft_code AND nc.fare_conditions=curr.fare_conditions AND nc.seats_per_class>=curr.seats_per_class
      )
    )
  ORDER BY a2.range ASC
  LIMIT 1
) ra ON TRUE
LEFT JOIN seat_summary rs ON rs.aircraft_code=ra.aircraft_code
LEFT JOIN seat_summary cs ON cs.aircraft_code=fi.current_aircraft_code
ORDER BY fi.flight_id ASC;
```

что делаю (объяснение решения):
1) **создаю cte'шки**, чтобы их использовать в основном запросе
2) **cte seat_counts**; выбираю атрибуты самолет и класс обслуживания, считаю, сколько мест каждого класса есть у конкретного самолёта, приводя к целому числу; беру данные из таблицы seats; группирую по самолету и классу обслуживания места, т.е. получаю для каждого самолета и его класса обслуживания количество мест данного класса обслуживания
3) **cte seat_summary**; выбираю код самолета из seat_counts, суммирую кол-во мест для каждого класса обслуживания для самолета, создаю объект json (`json_build_object('class', fare_conditions, 'seats', seats_per_class)`), где два ключа class и seats, соответственно для них два значения тип места, кол-во мест данного типа; в созданном объекте агрегирую объекты в массив, упорядочивая по fare_conditions (`json_agg(.. order by fare_conditions)`); группирую по коду самолета. т.е. на вход получаю cte seat_counts, на выходе код самолета, количество мест всего (по всем класса для данного самоллета), json объект
4) **cte flight_distances**; выбираю идентификатор рейса из flights; присоединяю данные аэропортов вылета (a1) и прилета (a2) через join по коду аэропорта; вычисляю расстояние между двумя аэропортами по формуле Хаверсина (см. выше), округляю до 1 знака после запятой и сохраняю в атрибут distance_km. т.е. получаю для каждого рейса, расстояние между аэропортами
5)  **cte flight_info**; выбираю идентификатор, номер рейса, аэропорты отправления и прибытия из flights; считаю все номера билетов (т.е. забронированные) (`left join boarding_passes bp on bp.flight_id=f.flight_id` соединяю с посадочными талонами. `count(bp.seat_no) as booked_seats` считаю. left, потому что рейс может быть без брони, но нужно вывести его, тогда для него booked_seats=0); беру расстояние distance_km из cte flight_distances (`join flight_distances fd on fd.flight_id=f.flight_id` присоединяю расстояния из cte flight_distance, т.е. если расстояние нет, то рейса не будет в выводе); беру код самолета из flights; извлекаю (->>'ru') из jsonb русское название модели самолета (`join aircrafts_data a on a.aircraft_code=f.aircraft_code` каждый рейс должен иметь самолет), также дальность полета в км (a.range); беру кол-во мест всего на самолете из cte seat_summary, присоединенный к flights (`left join seat_summary ss_current on ss_current.aircraft_code=f.aircraft_code` left опять же для того, чтобы гарантировать, что все рейсы из flights попадут в результат, даже если нет данных о местах для самолета. `coalesce(ss_current.total_seats, 0)` возвращает первое ненулевое значение в переданных аргументах, у меня передается два, если ss_current.total_seats = null, вернется 0); извлекаю (->>'ru') русские названия городов отправления и прибытия из jsonb, присоединяя данные об аэропотах (`join airports_data dep on f.departure_airport=dep.airport_code` аналогично с arr); группируем по всему, что выбирали, чтобы count правильно считал забронированные места
6) **основной slelect**; берем атрибуты из cte flight_info, кол-во место для каждого класса самолета, и атрибуты, описывающие рекомендованный самолет, присоедния все это left join, то есть все из flight_info попадет в результат, даже если нет данных о чем-то;
рассмотрим подробнее `left join lateral (..) ra on true`:
- lateral позволяет в подзапросе ссылаться на строки из предыдущих созданных таблиц
- выбираю все атрибуты из aircrafts_data для нового самолета, присоединяя к ним атрибуты из cte seat_summary
- фильтрую след образом: дальность полета нового самолета > расстояния между аэропортами & эта дальность <= текущей дальности & общее кол-во в новом самолете >= текущего (если null, то заменям на 0 с помощью coalesce)
- `not exists()` возвращает true, если подзапрос не возвращает ни одной строки. этот подзапрос сохраняет все классы обслуживания (1. все классы из текущего самолета должны быть в новом. 2. с не меньшим количеством мест)
- сортируем по дальности полета по возрастанию и берем первый (самый оптимальный)
сортируем итоговый вывод по идентификатору рейса по возрастанию

## пример вывода

```
flight_id                  | 1162
flight_no                  | PG0134
departure_city             | Москва
arrival_city               | Братск
booked_seats               | 51
distance_km                | 3834.2
current_aircraft_code      | 319
current_aircraft_model     | Аэробус A319-100
current_total_seats        | 116
current_max_range          | 6700
current_seats_by_class     | [{"class": "Business", "seats": 20}, {"class": "Economy", "seats": 96}]
recommended_aircraft_code  | 321
recommended_aircraft_model | Аэробус A321-200
recommended_total_seats    | 170
recommended_max_range      | 5600
recommended_seats_by_class | [{"class": "Business", "seats": 28}, {"class": "Economy", "seats": 142}]
```
есть рейс PG0134 из москвы в братск. мест забранировано 51. расстояние между аэропортами 3834.2 км. текущая модель Аэробус A319-100, ее дальность полета 6700 км. хочется найти дальность полета меньше, т.к. расстояние между аэропортами позволяет. есть вариант модели Аэробус A321-200, дальность полета которой 5600 км. хорошо, проверим не ухудшение классов обслуживания и кол-ва мест для каждого класса. 28>20, 142>96, buisness, economy сохранились значит на данный маршрут можно использовать самолет Аэробус A321-200. таким образом, замена самолета целесообразна экономически, т.к. 1) модель (скорее всего) дешевле в обслуживании, 2) увеличивается кол-во мест на рейс, что говорит о возможной большей выручке, ну и при всем этом сохраняется качество услуг.

## итог

исходя из моей гипотезы о том, что модели с высокой дальностью полета более дорогие в обслуживании, я оптимизировала распределение самолетов по маршрутам таким образом, чтобы снизить затраты авиакомпании и, возможно, увеличить прибыль с рейса, т.к. при менее затратной модели самолета количество мест >= чем было, а значит в пиковые периоды времени, когда есть спрос будет выше прибыль

### just

```
total_flights               | 33121
flights_need_replacement    | 942
```