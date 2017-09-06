Welcome to the coffeein.github.io wiki!


[Linux]메모리가 부족하지 않은 것 같은데 Swapping은 왜 일어나는 것일까?

SAR나 nmon 등 1분/5분 주기의 메모리 모니터링 결과를 보고 메모리가 충분한데도 불구하고 왜 Swapping이 발생할까 궁금해 하는 경우가 많이 있다. 시스템이 거짓말 할 리는 없고 swapping이 일어 났다는 것은 분명히 메모리가 부족했기 때문에 발생했을 것이다. 
그러면 어떤 상황일 때 swapping이 발생하는지 살펴보자. 
 
커널은 아래 공식에 의해 swap_tendency가 100에 도달할 때부터 스왑이 시작된다. swap_tendency가 도달했다는 의미는 메모리 확보를 위해 page scan보다 프로세스가 사용하는 inactive 페이지를 swap으로 옮기기 시작했다고 보면 된다. 
 
swap_tendency = mapped_ratio / 2 + distress + swappiness
 
mapped_ratio : 전체 메모리 중 어플리케이션이 사용하는 메모리 비율
어플리케이션의 사용메모리이므로 /proc/meminfo의 AnonPages 값으로 계산하면 됨
mapped_ratio = AnonPages / TotalMemory * 100
 
distress : 메모리 페이지 확보가 얼마나 어려운지 나타내는 지표  
  distress = 100 / (2 ^ priority)  
 priority
 12~7
 6
 5
 4
 3
 2
 1
 0
 distress
 0
 1
 3
 6
 12
 25
 50
 100
swappiness : 커널에 설정된 vm.swappiness 값. 디폴트는 60
 
 
평상시(메모리 확보가 어렵지 않은 상황)에는 swap_tendency가 100이 되기 위해서는 swappiness=60일 경우 mapped_ratio가 80이상부터 swapping이 발생한다. 
    swap_tendency = 80 / 2 + 0 + 60 = 100  <--- 평상시 distress 0
 
 
그러면 실제 메모리 상황 예제를 보면서 어떤 경우 swapping이 발생하는지 알아보자. 
다음 메모리 상황은 Memory 할당 요청이 많은 상태에서 0.5초마다 /proc/meminfo 상태를 캡춰한 것이다. (swappiness=60)
아래와 같이(붉은 글씨) mapped_ratio가 80 이상부터 swapping이 발생하는 것을 확인할 수 있다.
메모리 요청이 계속 발생하기 때문에 pagecache도 급속히 줄어드는 것을 확인할 수 있다. 
 
56 1504605362
MemTotal:        3828208 kB
MemFree:          710324 kB
MemAvailable:     817184 kB
Buffers:               4 kB
Cached:            70440 kB
SwapCached:            0 kB
Active:          2040512 kB
Inactive:         846596 kB
Active(anon):    2024908 kB
Inactive(anon):   803648 kB
Active(file):      15604 kB
Inactive(file):    42948 kB
SwapTotal:       4063228 kB
SwapFree:        4063228 kB
AnonPages:       2816796 kB   <----------- 2816796/3828208 * 100 = 73.58
Mapped:            27444 kB
Shmem:             11892 kB
Slab:             111464 kB
SReclaimable:      77624 kB
SUnreclaim:        33840 kB
561504605363 
MemTotal:        3828208 kB
MemFree:          457488 kB
MemAvailable:     564348 kB
Buffers:               4 kB
Cached:            72776 kB
SwapCached:            0 kB
Active:          2290412 kB
Inactive:         848752 kB
Active(anon):    2274808 kB
Inactive(anon):   805804 kB
Active(file):      15604 kB
Inactive(file):    42948 kB
Unevictable:           0 kB
Mlocked:               0 kB
SwapTotal:       4063228 kB
SwapFree:        4063228 kB
Dirty:                56 kB
Writeback:             0 kB
AnonPages:       3067328 kB      <----------------3067328/3828208 * 100= 80.12
Mapped:            29780 kB
561504605369
MemTotal:        3828208 kB
MemFree:          195516 kB
MemAvailable:     245804 kB
Buffers:               0 kB
Cached:            27392 kB
SwapCached:        97532 kB
Active:          2696056 kB
Inactive:         728756 kB
Active(anon):    2692384 kB
Inactive(anon):   718480 kB
Active(file):       3672 kB
Inactive(file):    10276 kB
Unevictable:           0 kB
Mlocked:               0 kB
SwapTotal:       4063228 kB
SwapFree:        3816096 kB
Dirty:                12 kB
Writeback:         61488 kB
AnonPages:       3301284 kB      <------- 3301284/3828208 * 100 = 86.23
Mapped:            14960 kB
Shmem:             13088 kB
Slab:             104304 kB
SReclaimable:      62856 kB
SUnreclaim:        41448 kB
561504605372
MemTotal:        3828208 kB
MemFree:           42392 kB
MemAvailable:      91508 kB
Buffers:               0 kB
Cached:            26152 kB
SwapCached:        84240 kB
Active:          2853064 kB
Inactive:         722092 kB
Active(anon):    2846236 kB
Inactive(anon):   716544 kB
Active(file):       6828 kB
Inactive(file):     5548 kB
Unevictable:           0 kB
Mlocked:               0 kB
SwapTotal:       4063228 kB
SwapFree:        3806016 kB
Dirty:                12 kB
Writeback:         58596 kB
AnonPages:       3445652 kB       <------- 3445652​/3828208 * 100 = 90.00
Mapped:            16376 kB
 
메모리 요청이 많은 프로세스가 종료되면 가용 메모리량은 바로 올라간다. 그래서 잠깐동안 요청하는 메모리량이 많았다면 1분 또는 5분 주기의 모니터링 데이터에는 부족상황이 안보였을 수도 있다. 
 
 
 
# free
              total        used        free      shared  buff/cache   available
Mem:        3828208     1157792     2335116        6704      335300     2597672
Swap:       4063228       69828     3993400
 
 
그리고 위의 free 결과와 같이 process 에서 swap out 된 page 들은 해당 application 에 의해 page fault 가 일어나기 전까지는 Swap 영역에 머물게 되고 해당 process 가 죽을때 swap 에 있던 page 들은 회수가 된다. 
그래서 한번 swapping이 많이 발생한 후에 가용 메모리가 많음에도 불구하고 Swap Usage가 높은 이유는 swap out된 process가 아직 살아있기 때문이다. 어떤 프로세스가 swap을 사용하고 있는지는 smem -t 명령어로 쉽게 확인할 수 있다. 
 
 
시스템 성능 향상을 위해 Swapping을 최대한 적게 하는 것이 유리하다. Swap빈도를 관리자가 조절할 수 있는 부분은 vm.swappiness 뿐이므로 이 값을 작게 설정할 수록 swap 빈도는 낮추게 된다. 그러나 메모리 사용률이 높아지면(mapped_ratio와 distress가 증가) 당연히 스왑은 사용된다. 
최대한 스왑 빈도를 줄이기 위해 swappiness 값을 0으로 설정할 경우 page cache까지 다 회수한 후 스왑을 사용하게 된다.
0이라고 Swapping을 disable하는 것은 아니다. 
단, swappiness=0일 경우 2.6.32-303.el6 and 2.6.32-600.el6 버전 등에서는 버그로 인해 OOM이 발생할 수 있다. 
 
결론은 메모리가 완전히 고갈되기 전에 스왑이라도 확보하는 것이 운영에는 좀더 효과적일 수 있으므로 swappiness 값을 1~10으로 설정하도록 한다. 
물론 항상 낮은 값이 정답은 아니므로 운영 업무 또는 상황에 따라 최적의 값을 찾아 적용해야 한다. 
그리고 swappiness가 작은 데도 Swapping이 자주 발생한다면 메모리 사용률 분석 및 메모리 증설도 고려해 봐야 할 것이다. 