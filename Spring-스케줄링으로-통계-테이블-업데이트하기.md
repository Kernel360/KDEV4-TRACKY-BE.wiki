## 1. 스케줄링 기능 활성화
@EnableScheduling을 메인 애플리케이션 클래스 혹은 별도 설정 클래스에 추가하세요.
```java
@SpringBootApplication
@EnableScheduling
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

## 2. 스케줄러용 서비스 클래스 작성
비즈니스 로직(원시 데이터 집계 → MonthlyStatisticEntity 생성/업데이트 → 저장)을 담당할 서비스 메서드를 만들고, 이를 @Scheduled로 실행합니다.

```java
@Service
@RequiredArgsConstructor
public class StatisticScheduleService {

    private final RawDataRepository rawDataRepo;
    private final MonthlyStatisticRepository statRepo;

    // 매일 새벽 1시(Asia/Seoul) 실행
    @Scheduled(cron = "0 0 1 * * *", zone = "Asia/Seoul")
    @Transactional
    public void refreshMonthlyStatistics() {
        LocalDate today = LocalDate.now(ZoneId.of("Asia/Seoul"));
        LocalDate monthStart = today.withDayOfMonth(1);
        LocalDate monthEnd   = today.withDayOfMonth(today.lengthOfMonth());

        // 1) 원시 데이터 조회 (예: 차량 운행 로그)
        List<RawDrivingData> rawList = rawDataRepo.findByDateBetween(monthStart, monthEnd);

        // 2) 집계 로직 (예시: bizUuid별 합계 계산)
        Map<String, MonthlyAggregation> aggMap = rawList.stream()
            .collect(Collectors.groupingBy(
                RawDrivingData::getBizUuid,
                Collector.of(
                    MonthlyAggregation::new,
                    MonthlyAggregation::accumulate,
                    MonthlyAggregation::combine
                )
            ));

        // 3) 통계 엔티티 생성/업데이트
        List<MonthlyStatisticEntity> stats = aggMap.entrySet().stream()
            .map(e -> MonthlyStatisticEntity.create(
                e.getKey(),
                monthStart,
                e.getValue().getTotalCarCount(),
                e.getValue().getNonOperatingCarCount(),
                e.getValue().getAvgOperationRate(),
                e.getValue().getTotalDriveSec(),
                e.getValue().getTotalDriveCount(),
                e.getValue().getTotalDriveDistance()
            ))
            .toList();

        // 4) 저장 (기존 같은 키의 레코드가 있으면 덮어쓰기 또는 delete+insert 등)
        statRepo.deleteByDate(monthStart);
        statRepo.saveAll(stats);
    }
}
```
@Scheduled(cron = "...", zone = "...")

- 매일 새벽 1시에 실행 (0초 0분 1시 * * *)

- zone을 지정하면 서버 기본 타임존과 상관없이 일정하게 실행됩니다.

트랜잭션

- @Transactional을 걸어 한 번에 처리되도록 합니다.

- 오류 발생 시 롤백되어 중간 데이터가 남지 않습니다.

## 3. 리포지토리 예시
```java
public interface RawDataRepository extends JpaRepository<RawDrivingData, Long> {
    List<RawDrivingData> findByDateBetween(LocalDate start, LocalDate end);
}

public interface MonthlyStatisticRepository extends JpaRepository<MonthlyStatisticEntity, Long> {
    // 특정 월(또는 날짜) 기준 삭제
    @Modifying
    @Query("DELETE FROM MonthlyStatisticEntity m WHERE m.date = :month")
    void deleteByDate(@Param("month") LocalDate month);
}
```

## 4. 집계용 도우미 클래스 (선택)
```java
@Getter
@NoArgsConstructor
public class MonthlyAggregation {
    private int totalCarCount;
    private int nonOperatingCarCount;
    private long totalDriveSec;
    private int totalDriveCount;
    private double totalDriveDistance;
    // avgOperationRate는 나중에 계산하거나 accumulate 단계에서 처리

    public void accumulate(RawDrivingData d) {
        totalCarCount = Math.max(totalCarCount, d.getCarCount());
        // ... 기타 필드 집계 로직
    }

    public MonthlyAggregation combine(MonthlyAggregation other) {
        this.totalDriveSec       += other.totalDriveSec;
        this.totalDriveCount     += other.totalDriveCount;
        this.totalDriveDistance  += other.totalDriveDistance;
        // ...
        return this;
    }

    public double getAvgOperationRate() {
        // 예: 운행시간/전체시간 비율 계산
        return totalDriveSec / (double)(totalCarCount * 24 * 3600);
    }
}
```