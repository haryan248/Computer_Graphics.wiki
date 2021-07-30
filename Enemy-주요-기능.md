## ○ 플레이어 추적

<p align="center">
<img src="https://user-images.githubusercontent.com/51049245/127661870-6c8f7826-c2ea-493b-a807-6ada9166739e.png">
<img src="https://user-images.githubusercontent.com/51049245/127661882-fae84fca-f5d8-4928-a964-19702a6c478c.png">
<img src="https://user-images.githubusercontent.com/51049245/127661885-3b32b38e-a479-4413-a3ea-da6a37dee577.png">
<img src="https://user-images.githubusercontent.com/51049245/127661889-f524489f-d8ca-41e5-a045-b87d64c3ec86.png">
</p>
* 적은 플레이어의 위치를 타겟으로 한다.
* Unity의 Navigation을 통해 Bake하고 플레이어를 추적한다.
* 적의 움직이는 애니메이션은 Animator를 통해 걷기를 구현.

## ○ 근거리 공격
<p align="center">
<img src="https://user-images.githubusercontent.com/51049245/127662057-a1752a25-9e88-459d-9850-71bd6d189bdf.png">
<img src="https://user-images.githubusercontent.com/51049245/127662064-8ed76744-b1df-41cf-b390-a2f4ff99e792.png">
<img src="https://user-images.githubusercontent.com/51049245/127662069-2bd1bba8-616e-4c19-8f0f-c0740889b992.png">
</p>


* 적의 무기 타입이 근거리인지 확인하고 공격을 실행한다.
* 공격 애니매이션은 Animator를 통해 구현
* 공격 범위를 활성화하여 피격이 가능하도록 한다.

## ○ 원거리 공격
<p align="center">
<img src="https://user-images.githubusercontent.com/51049245/127662208-ee2ce7ca-5fc2-470b-a0ed-cda9774e1724.png">
<img src="https://user-images.githubusercontent.com/51049245/127662241-718a8132-bc35-4a8a-a2ed-301131aac527.png">
</p>

* 적의 무기 타입이 원거리인지 확인하고 공격을 실행한다.
* 총알이 나가는 위치에서 벡터를 통해 총알을 발사한다.
* 탄피가 나가는 위치에서 벡터를 통해 탄피를 배출한다.
* 총알을 쏘는 모션은 Animator를 통해 구현

