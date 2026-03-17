## 001 — ICC World Cup: matches played / won / lost

### Question

create table icc_world_cup
(
Team_1 Varchar(20),
Team_2 Varchar(20),
Winner Varchar(20)
);
INSERT INTO icc_world_cup values('India','SL','India');
INSERT INTO icc_world_cup values('SL','Aus','Aus');
INSERT INTO icc_world_cup values('SA','Eng','Eng');
INSERT INTO icc_world_cup values('Eng','NZ','NZ');
INSERT INTO icc_world_cup values('Aus','India','India');

select * from icc_world_cup;

### Solution

```sql
select team_name, count(1) as noof_mat_played , sum(win) as noof_matches_won,
count(1)-sum(win) as noof_mat_lost from
(select team_1 as team_name, case when winner=Team_1 then 1 else 0 end as win from icc_world_cup
union all
select team_2 as team_name, case when winner=Team_2 then 1 else 0 end as win from icc_world_cup)
group by team_name
order by noof_matches_won desc
```

### Explanation

_TODO: add your explanation._
