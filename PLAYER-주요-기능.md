## ○ 방향키 이동

<p align="center">
<img width="300" src="https://user-images.githubusercontent.com/51049245/127661014-4dc9eaf3-121c-4122-9e1c-3b582ebe66f0.png">
<img width="300" src="https://user-images.githubusercontent.com/51049245/127661020-70bb5101-bfd5-4639-979a-c70c9903d4a0.png">
<p>

Unity내 Input manager에 Horizontal과 Vertical을 통해 벡터를 구하고 플레이어의 움직임을 구현한다. 


<p align="center">
<img width="300" src="https://user-images.githubusercontent.com/51049245/127661142-0d09cac2-9e91-40e2-84ff-eb25d45d2534.png">
<p>

플레이어의 움직이는 애니메이션은 Animator를 통해 달리기와 걷기를 구현.


## ○ 점프와 회피


<p align="center">
<img width="300" src="https://user-images.githubusercontent.com/51049245/127661216-51077b89-8e8d-486f-bbfd-fb936c055757.png">
<p>
* Unity내 Input manager에 있는 Jump를 통해 벡터를 구해 점프를 구현

* Unity내 Input manager에 회피를 추가하고, 이동하고 있는 방향 벡터로 회피를 구현 

○ 아이템 획득

<p align="center">
<img width="300" src="https://user-images.githubusercontent.com/51049245/127661293-d46a8c74-d818-4ee0-8d67-5aa1480bee39.png">
<p>
* 플레이어는 태그 이름을 통해 Item인지 확인하고, Item type으로 아이템을 구별한다.

* 코인을 획득할 경우 코인의 Value만큼 증가

* 체력을 획득할 경우 체력의 Value만큼 증가

## ○ 피격과 사망


<p align="center">
<img width="300" src="https://user-images.githubusercontent.com/51049245/127661400-6c492c39-afb7-440f-af62-52123b20954a.png">
<img width="300" src="https://user-images.githubusercontent.com/51049245/127661433-a2bec3a7-c595-40c9-8f76-f84be016cf69.pngg">
<p>

* 태그가 “EnemyBullet”일 경우 적의 무기의 damage만큼 체력을 감소

* 플레이어가 피격 시 OnDamage 코루틴을 실행하고, 체력이 0이하가 되면 플레이어가 사망한다.

## ○ 상점 입장

<p align="center">
<img width="300" src="https://user-images.githubusercontent.com/51049245/127661514-8f7ddcff-aa54-4d88-b5f8-301e73d3d254.png">
<img width="300" src="https://user-images.githubusercontent.com/51049245/127661521-b4db0bb1-be14-439f-8fac-7eb597de54fc.png">
<p>

Unity내 Input manager에 상호 작용 키를 추가하고, 상점에 입장할 수 있도록 한다.


