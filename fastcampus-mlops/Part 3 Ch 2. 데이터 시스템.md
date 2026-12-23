심지어 이것도 중요한데 못 다뤘다고;
다 중요한듯...

# 01. 데이터 웨어하우스
## 데이터 웨어하우스란?
>  다양한 데이터 소스를 수집, 통합, 적재, 관리하는 시스템
>  데이터 웨어하우스에 적재를 위해 ETL 혹은 파이프라인을 구성
>  대량의 데이터를 이용하여 분석 및 가공할 때 데이터 웨어하우스의 OLAP 쿼리를 바탕으로 분석 수행

데이터 웨어하우스랑 데이터베이스랑 뭐가 다른가요
데이터 웨어하우스 안에 데이터베이스도 있고 파일도 있고 로그도 있다

SS3? GCS와 차이? -> 이 두 개가 뭐지
데이터 웨어하우스는 파일로 저장되어 있는 게 아니라 테이블로, 뭔가 structed된 그런 구조로 되어있다고 함? 그래서 초기에 데이터를 저장할 때에 구조를 맞춰서 저장해주지 않는다면 저장이 되지 않는다는 차이점이 있음

왜? -> 데이터 웨어하우스에 저장을 하게 된다면 SQL이라고 하는 일반적인 쿼리문을 통해서 데이터를 빠르게 조회하고 분석하기에 알맞는 형태로 관리되는 시스템이라 적재한 중앙 데이터에서 빠르게 데이터를 쿼리로 조회하고 분석하는데 좀 용이하다는 특징이 있고, 데이터가 쌓여도 빠르게 조회할 수 있다는 그 이점으로 이용되는 도구라... 그래서 비즈니스 적으로는 자신의 서비스에 맞게 잘 구조를 만드는 것에 있음

최근에 data driven development라든가 용어들이 많이 나왔는데 그 본연의 의미는 사용자가 어떻게 행동할지 모르니까 그 행동 데이터를 다 로그로 수집해서 그 데이터들을 중앙화 데이터 시스템에 적재하고 거기서부터 다차원 분석을 통한 인사이트를 얻는 건데, 그것도 데이터 웨어하우스를 통하게 됨.

데이터 웨어하우스가 없더라면 이런 걸 탐색하고 조회하는 것에 문제가 많기 때문이 아닐까? 하고 ... 그래서 대용량 데이터를 다루는 것에는 이러한 도구들을 

## 데이터 베이스 vs 데이터 웨어하우스 
<img width="1396" height="612" alt="image" src="https://github.com/user-attachments/assets/b1e60601-64fc-4417-9579-58612742469a" />

사실 실제로도 유사하긴 하다

트랜잭션? 지원이 특징이고, 애시드 원칙? 을 준수
애시드 원칙이란 -> 원자성, 일관성, 독립성, 지속성 이 네 가지가 수행된다는 것을 보장하기 위한 성질? Atomicity, Consistency, Isolation, Durability 이 네 가지를 의미하고
마치 QoS 처럼... 이러한 성질들을 수행한다는 그 보장을 위해서 인 거 같기도 하고
-> 즉, 쿼리가 실패한다 해도 그 파일 자체에는 아무런 변동이 없음을 보장

데이터 웨어하우스는 저런 게 없어서 데이터 자체에 문제가 있어도 그걸 보장할 수가 없다? 

클러스털이 또한 데이터 탐색 부분에서 좀 더 강해지기 위함인듯?

OLAP OLTP가 뭐지

## OLAP
> Online analyitical processing
>  트랜잭션을 지원하는 OLTP와 달리 복잡한 쿼리를 통해 다차원으로 데이터를 분석하는 기술. 
>  거대 데이터를 빠르고 효율적으로 분석하는데 초점을 맞추고 있어 제품 데이터 혹은 로그 데이터 분석에 적합
>  보통 데이터 웨어하우스, 쿼리 엔진은 OLAP 형태로 동작

참고로 OLTP는 online transaction processing. 

쿼리 엔진이란?
어떤 스토리지 안에 다양한 데이터가 있을 수 있음 (parquet, csv, json...) 이런 데이터들을 분석할 수 있게 도와주는 도구가 쿼리 엔진. 실질적인 구조가 데이터 웨어하우스랑 큰 차이는 없음. 근데 앞에 적었듯 다양한 데이터 타입이 있을 텐데 이거에 맞게 하나하나 매핑을 해줘야 하고 또 이런 테이블에 대한 정보가 있는 그 메타데이터를 저장하는 메타스토어라는 것도 필요하고... -> 이런 게 데이터 삭제 및 조작하는 그런 과정에서 좀 불편함이 있을 수 있음

보통 데이터 웨어하우스는 계속 떠있는 구조고, 그래서 비용도 크고. 쿼리 엔진은 필요할 때 키고 쓰고 끄고 하는 형태고, 비용 효율적이고. 

## 데이터 웨어하우스의 장점
1. 복잡 쿼리 지원
	다차원 분석 및 컬럼 특화 조회가 가능하므로 복잡 쿼리 및 서브 쿼리도 빠른 응답 시간으로 조회 가능
2. 빠른 조회 성능
	 거대 데이터 분석에 특화된 구조로 높은 IOPS 성능으로 조회 및 프로세싱 지원
3. 넓은 생태계
	 데이터 ETL 및 파이프라인, 비즈니스 인텔리전스 도구 등 다양한 생태계에 호환되는 구조로 확장 및 연동이 쉬움
4. 쉬운 사용성
	 SQL을 기반으로 정형 데이터를 분석하므로 데이터베이스에 익숙한 사용자에게 친숙한 인터페이스 제공

- 데이터베이스는 Row 형태?
- 그리고 웨어하우스는 각 column 별로 서버에 올려놓기도?
- IOPS는 어떤 성능 지표 같고

## 데이터 웨어하우스의 한계점
1. 높은 비용
	 상대적으로 구축 및 운영에 비용이 발생하고 조회 대상의 데이터 크기가 커질 경우 비례하여 비용 증대
2. 구축 난이도
	 일부 데이터 웨어하우스의 구축 난이도가 높으며 데이터 웨어하우스 최적화를 위한 전문 조직 구성 필요
3. ETL 구성 비용
	 데이터 수집을 위한 ETL을 구성하는 비용이 높고, 데이터 변경에 따라 ETL 구성에 오류가 발생할 수 있어 주기적인 관리 요구
4. 비정형 데이터 미지원
	 비정형 데이터 처리에 적합하지 않아 비정형 데이터 처리 시 데이터레이크 구성 요구

데이터 이동하고 이런 곳에 컴퓨팅 자원을 좀 쓴다는듯
심지어 데이터를 저장하고 있다는 그 디스크 사용 때문에도 요금이 나가나봄

중앙 저장소로 계속해서 이관되고 ETL 구성을 돌아가는 그 파이프라인이 잘 유지가 안 됨. 데이터 구조가 바뀐다든가, 뭐 너무 파일이 크다든가, 등등...

로그가 txt로 나온다고 치면 이걸 잘 슬라이싱을 해서 컬럼으로 만들어서 데이터 웨어하우스에 넣어줘야 하고
비정형 데이터를 쓰러면 데이터 레이크를 이용해야 하고 

## 데이터 웨어하우스 종류
- Google BigQuery
	- fully-managed 데이터 웨어하우스
	- 사용한 만큼만 비용으로 청구
	- 사용 및 도입이 간편하나 비용 효율화 측면에서 다른 데이터 웨어하우스에 비해 부담 존재
- Amazon Redshift
	- Compute 용량을 선택하여 할당한 Instance의 월/년 별 비용 청구
	- 직관적인 구조로 운영이 가능하나 비용이 비교적 비싸고 instance 조정에 중단 존재
- Databricks
	- Compute 용량을 선택하거나 서버리스 운용 선택지 제공
	- 비용이 저렴하고 여러 CSP를 지원하는 이점 존재
	- 레이크 기능도 포괄적으로 운용하나 워크로드 도입 난이도 높음
- Snowflake
	- Compute 용량을 선택하여 할당한 Instance의 월/년 별 비용 청구
	- 비용이 저렴하고 여러 CSP를 지원하는 이점 존재. 다만 데이터 레이크 기능을 호환하지 않음

Compute 용량을 선택한다는 게 뭐 API처럼 사용한만큼 지불 이런 게 아니라 대충 이 정도 Compute 용량의 인스턴스를 빌려서~ 뭐 구동 이런 구조인듯

# 02 데이터 레이크 vs 데이터 웨어하우스
## 데이터 레이크란?
>  데이터 레이크는 비정형 데이터, 반정형 데이터, 정형 데이터 등의 다양한 형태의 대량 데이터를 보관하기 위한 목적의 저장소
>  저장소 특성상 원시 데이터와 비가공 데이터 모두를 수집받을 수 있고 따라서 수집을 위한 형태 제약이 없다
>  이런 특성으로 가급적 원본 데이터를 세부적으로 분석해야 할 때 이로부터 인사이트를 얻을 수 있음

## 데이터 레이크 vs 데이터 웨어하우스
데이터레이크는 데이터가 정돈이 되어있든가 그렇진 않고 마구잡이로 배치되어있다. 추가적인 데이터를 넣을 때에도 그냥 넣으면 되고

데이터 웨어하우스는 기본적으로 분석을 하기 위한 준비가 되어 있어야 한다. 데이터를 분석에 용이한 형태로 제약을 두기 때문에 데이터를 넣고 싶다고 마음대로 넣을 수 있는 것은 또 아니고 테이터 웨어하우스가 가진 어떤 스키마 규칙에 따라서 들어갈 수 있다 -> 따라서 데이터를 변환하는 과정이 필요하고, 다만 초기에 데이터를 넣는 단계에서 이 변환이 들어가기 때문에 분석할 때에는 편하다 

<img width="1398" height="621" alt="image" src="https://github.com/user-attachments/assets/a1c70e1e-0711-4549-a539-c3cb9894ae60" />

데이터 레이크에서의 코드 작성은 SQL이 아님!
데이터 소실은 데이터 가공 할 때 변환하는 그 과정에서 소실이 발생할 수 있다는 이야기인듯
+ ETL vs ELT
+ ETL은 데이터 웨어하우스
+ ELT는 데이터레이크
	+ ELT가 조금 더 트렌드?

최근엔 이 모든 걸 합쳐버린 레이크하우스란 것도 존재한다고

예시로는 스파크라는 게 있다고
어떤 저장소에 파일들이 마구잡이로 있고, 스파크란 애가 거기서 정보들을 뽑아 매핑해주고 변환해주는 과정을 거치게 되고, 만약 그 파일을 다시 또 어떠한 저장소에 저장하게 된다면 이건 이제 레이크하우스 구조가 된다고 함 -> 물론 그만큼 관리 비용 같은 게 늘어난다는 것

# 03 빅쿼리 시작하기
구글 BigQuery

## 빅쿼리 특징
- Fully-managed: 서버리스 구조로 서버 스펙이나 서버 상태를 관리할 필요 없이 쿼리에 집중 가능
- On-demand: 사용한 만큼의 금액을 지불 (사용 기준: 스캔된 데이터의 용량)
- Data warehouse: 정형, 반정형 데이터 적재 및 조회에 적합
- 실시간 분석 지원: 스트리밍 데이터 수집 기능을 제공하여 실시간 데이터 적재 및 분석 가능
- ML 기능 확장: Vertex AI 및 BQML(Big Query Machine Learning) 기능을 통한 쿼리에서 ML 기능 확장 가능 

BQML은 뭐 컬럼에 대해서만 학습 결과 추론 결과 내보내기 이런 거인듯

## 빅쿼리 데이터 계층
<img width="1600" height="1116" alt="image" src="https://github.com/user-attachments/assets/b28c4734-1d98-471f-8e8b-81c8303af7af" />

이런 구조인데, 우리 강의에선 Organization 까진 안 건드리고

프로젝트 - 데이터셋 - 테이블 구조라고
<img width="2258" height="762" alt="image" src="https://github.com/user-attachments/assets/ce234fbd-cb6b-43c7-9dc9-66aab1f4b3e3" />

흠 그렇군

>  BigQuery는 Google의 완전 관리형, 노옵스(NoOps), 저비용 분석 데이터베이스입니다. BigQuery를 사용하면 관리할 인프라가 없어도 테라바이트 단위의 데이터를 쿼리할 수 있으며 데이터베이스 관리자도 필요하지 않습니다. BigQuery는 친숙한 SQL을 사용하며 종량제 모델을 활용할 수 있습니다. BigQuery는 데이터를 분석하여 의미 있고 유용한 정보를 찾는 데 집중할 수 있게 해줍니다.

라는 말을 하네. NoOps;
# 04 빅쿼리 다차원 분석
이거 빌링이 나간다고 하니 일단 강의를 보는 정도로 하자...

일단 쓸 때엔 pandas-gbq, (구글 빅 쿼리) 라이브러리를 이용
판다스랑 구글 빅쿼리랑 호환되게 맞춰주는 그런 거인 것 같고 

https://docs.cloud.google.com/bigquery/docs/sandbox?hl=ko
이걸 좀 이용해볼까? 비슷한 것이긴 한디


# 05 실시간 데이터 처리
## 빅 쿼리 스트리밍
<img width="1401" height="618" alt="image" src="https://github.com/user-attachments/assets/34391b8b-e0e1-4638-9ff6-1c362f5b84ee" />

이런 차이를 가지고 있는데
구글이 가지고 있는 컴퓨팅 자원을 이용해서 데이터 처리를 실시간으로 하나봄

데이터 무결성 보장 어려움? = 뭐 중복된 데이터가 있다든가...

뭐 데이터를 추가하는 동시에 검색을 할 수 있다든가, 그런 기능이 있음

실습?
따로 뭐 특별한 건 없는데
BigQuery 문법을 좀 더 알아둬야 할듯 싶음

원래 모델 서빙하는 부분에서 Kafka를 이용한다든가 할 수 있다고 한다

# 06 Airflow 시작하기
Apache Airflow

처음엔 에어비엔비가 만들었다가 아파치로 
뭔가 반복 작업을 하게 해준다? Kron Job 처럼?
DAG 안에 태스크를 정의하고, 태스크와 태스크 사이를 연결하는 형태

## DAG
<img width="1226" height="407" alt="image" src="https://github.com/user-attachments/assets/e98d2c2f-16be-412d-86c2-5b20af28abac" />


이런 비순환 구조를 가지고 있는 방향성을 가지고 있는 그래프. 2A 2C가 끝나면 3A가 되고... 같은 형태의 구조 

## 실습
도커 컴포즈로 해볼 것이다?
왜냐면 Airflow 안에 Airflow worker, web server, scheduler, celery, redis... 이런 걸로 Queue로 만들고 하기 위해서 다양한 것들이 필요하다

- `airflow-scheduler` - The [scheduler](https://airflow.apache.org/docs/apache-airflow/stable/administration-and-deployment/scheduler.html) monitors all tasks and Dags, then triggers the task instances once their dependencies are complete.
- `airflow-dag-processor` - The Dag processor parses Dag files.
- `airflow-api-server` - The api server is available at `http://localhost:8080`.
- `airflow-worker` - The worker that executes the tasks given by the scheduler.
- `airflow-triggerer` - The triggerer run an event loop for deferrable tasks.
- `airflow-init` - The initialization service.
- `postgres` - The database.
- `redis` - [The redis](https://redis.io/) - broker that forwards messages from scheduler to worker.

뭐 이렇게라고 하긴 하네 공식 페이지에서도 

근데 문제는 SELinux 문제가 자꾸 생긴다... :z 쓰는 법을 좀 알아야 할듯;

```
airflow-init-1 | /opt/airflow/config: airflow-init-1 | total 192 airflow-init-1 | drwxr-xr-x. 1 1000 root 22 Nov 12 09:58 . airflow-init-1 | drwxrwxr-x. 1 1000 root 26 Nov 12 09:58 .. airflow-init-1 | -rw-------. 1 1000 root 196307 Nov 12 09:58 airflow.cfg airflow-init-1 | ls: cannot open directory '/opt/airflow/dags': Permission denied airflow-init-1 | ls: cannot open directory '/opt/airflow/logs': Permission denied airflow-init-1 | ls: cannot open directory '/opt/airflow/plugins': Permission denied
```

이런 식으로 발생 

보통 계정 연결을 할 떄엔 admin-connection에 있는 그걸 쓴다?
(코드에 저장하는 게 아니라 뭔가 커넥션이라는 추상저장체에 저장이 된다는듯)

코드가 오래되어서 생긴 문제가 한 번 발생했고

```
docker compose down --volume --rmi all
```
을 통해 깨끗하게 제거할 수 있다

# 07 데이터셋 관리
데이터셋을 관리하는 저장소가 많은데
HuggingFace Dataset Management 를 많이 쓴다고

그래서 예시로는 에어플로우 -> Create Job 해서 -> BigQuery -> Google Cloud Storage -> Pandas DataFrame -> HuggingFace에 올라가는 그런 구조다
## Medallion Arcitecture
1. Bronze
	1. 테이블 형태의 원본에 가까운 버킷
	2. Raw로부터 DW로 적재하기 위해 정형화 하거나 schme type에 맞추기 위한 최소한의 변환만 이루어진 원본에 가까운 데이터
2. Silver
	1. Cleansing이 적용된 버킷
	2. Bronze로부터 사용하지 않을 컬럼과 Invalid value를 filtering한 결과물을 보관
	3. 일부 데이터 손실은 발생하나 남는 데이터는 원본과 동일
3. Gold
	1. Business Insight를 가진 버킷
	2. Silver로 부터 필요한 데이터들을 Join, aggregation을 통해 가공하여 비즈니스나 프로젝트에 필요한 형태의 데이터로 정제한 최종 결과물
	3. 정제 과정에서 대부분의 데이터 손실이 발생함

원래 기존에는 잘 읽을 수도 없는 로그성 데이터가 굉장히 많을 텐데 그런 걸 이제 가공하고 가공한 그런 그림을 의미하는 거 같음

## DVC
Data Version Control

말 그대로 버전 컨트롤을 하는 것이겠지...
기법 이름이 아니라 프로그램 이름이다

# 08 데이터 품질 모니터링
뭔가 모르는 데이터가 나왔을 때 모델 품질이 하락할 수도 있다. 근데 그런 이상한 데이터나 원래 범주를 벗어난 데이터는 늘 일어날 수 있고 그걸 이제 뭐 사용자나 개발자들끼리 어떻게만 하자 말로 해결할 수 없으니 시스템적으로 생각을 해보는 게 좋다 MLOps라면...

저번에도 말한 모델 드리프트 상황이 일어날 수 있음 시간이 지남에 따라 모델의 성능이 떨어지는 그런 상황

MLOps는 이런 드리프트가 발생했을 때 빠르게 확인하고 조치하는 그런 시스템을 구성하는 것에 있겠음

즉 어떤 데이터 분포라든가 그런 것이 변경됨에 따라 모델 정확도가 떨어질 수 있다는 것에 있음

## 실습!
데이터 분석 도구
Facet, 패싯? 
누락 데이터 등 다양한 데이털르 분석해주는 도구임. Feature에 대한 어떤 양상을 보기가 좋다

Evidently AI
이 도구에도 데이터 드리프트를 확인해주는 기능이 있고, 여기서 데이터 드리프트 스코어를 뽑아내고 데이터 양상을 보여주는 기능을 제공한다.

# 09 데이터 워크플로 구성
이건 윗부분에서 말했던 워크플로를 직접 해보는 실습!

그래서 예시로는 에어플로우 -> Create Job 해서 -> BigQuery -> Google Cloud Storage -> Pandas DataFrame -> HuggingFace에 올라가는 그런 구조다

이 구조를 말하는 것이며 

