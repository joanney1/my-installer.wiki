

<account.prop>
OS 계정 생성 시 사용할 계정 정보를 가지고 있다.

HomeDir?:MySQL이 사용할 OS 계정의 home directory
GroupNm?:MySQL이 사용할 OS 계정의 group name
GroupNum?:MySQL이 사용할 OS 계정의 Groump number
UserNm?:MySQL이 사용할 OS 계정의 User name
UserNum?:MySQL이 사용할 OS 계정의 User number
Shell:Account 생성 시 사용할 shell 종류
PassWD:OS 계정의 설정할 패스워드

<conf.prop>

my.cnf 를 생성 시 사용할 정보를 가지고 있다.

Port=포트번호

Socket=소켓파일이름

CharSet?=캐릭터셋

CollationServer?=collation_server 정보

LongQueryTime?=slow query로 설정할 설정 정보

MaxConn?=max_connection 설정값

DataDir?=datadir 설정값

LogBin?=log-bin 활성화 여부

LogSlowQuery?=slow query 파일 명

TmpDir?=tmpdir 설정값

InnLogHomeDir?=InnoDB 기본 디렉토리 정보

TranISO=트랜잭션 isolation 정보

InnDataFilePath?=InnoDB system tablespace가 생성될 영역

InnFilePerTableYN=fil per table 모드 활성화 여부

InnBufferInst?=버퍼 사이즈 인스턴스 갯수

BinLogFormat?=바이너리 로그 포맷 종류

GtidMode?=gtid mode 종류

ErrorLog?=에러로그 설정값

RelayLog?=릴레이로그 설정값

<inst.prop> BaseDir?= BinaryFile?= SymbolicLink?= HOST= MemSize?= MyVersion?= InstallType?= IPAddress= RootPW= DefaultDir?=

<master.prop> DualYN=!{DaulYN} SlaveIPList=!{SlaveIPList}

<slave.prop> MasterIP= MasterPort?= MasterUser?= MasterPassWD= LoadDataYN= DumpFilePath?= ReplSCHEMA= ReplTABLE= TransTYPE= LocalDIR=
