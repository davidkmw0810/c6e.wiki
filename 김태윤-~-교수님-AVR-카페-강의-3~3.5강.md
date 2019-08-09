교수님 카페강의 3강 - AVR 프로세서 선택이유

- 임베디드 개발자로 가는길

	8비트 펌웨어 개발 -> RTOS BSP 개발 -> Non RTOS BSP 개발

- 8비트 펌웨어 개발 반드시 권장; CPU 데이터시트를 가장 많이 읽어 보는 시기가 바로 8비트 프로세서를 제어할 때이기 때문. 본인의 노력 하에 충분히 독파 가능한 분량의 8비트 CPU 부터 다뤄보도록 권장

### MCU / MPU

	- MPU - Intel CPU와 같이 CPU Core의 연산 능력을 중심으로 설계된 마이크로 프로세서 
	- MCU - 임베디드 제품등에 사용되는 AVR이나 ARM 기반의 프로세서처럼 외부 주변장치들을 제어하기 위한 별도의 컨트롤러등을 중심으로 설계된 마이크로 프로세서

### CPU = CPU Core(Architecture) + CPU Peripherals(Controllers)

	- 마이크로 프로세서는 ALU를 중심으로 연산처리를 담당하고 있는 CPU Core와 CPU Core에서 연산된 결과로 실제 하드웨어(CPU 내부장치 - 타이머/카운터 , CPU 외부장치 - LED 등)를 제어하는 역할을 담당하고 있는 CPU(내부) Peripherals 로 구성되어 있으며, 이 둘간에는 시스템 버스(Bus)라는 하드웨어 버스로 연결

### Embedded Software ≒ Register Setting

	- 개발자 입장에서 하드웨어는 크게 두가지로 나눠 생각 할 수 있음 - 능동 소자 / 수동 소자

		능동 소자 : CPU나 인터넷 접속을 가능하게 하기위한 Ethernet칩처럼 자기 스스로 어떻게  동작해야 할지 소프트웨어를 통해 결정할 수 있는 하드웨어

		수동 소자 : LED나 Button 처럼 자기 스스로 어떻게 동작해야 할지 결정할 수 없기 때문에 능동 소자와 연결하여 능동 소자에 의해 간접적으로 제어되는 하드웨어

	- 임베디드 소프트웨어 : 능동 소자를 제어하는 소프트웨어

	- 능동 소자를 소프트웨어로 제어하는 방법은 레지스터 비트값을 설정하는 것 밖에 없음

	- Pentium 프로세서나 AVR 프로세서나 소프트웨어로 제어하는 방법은 같다.

### AVR 프로세서 선택이유 추가

	- 프로세스 성능 - 클럭으로 비교

	- 클럭 - CPU Core에 공급되는 클럭 주파수

	- CPU는 3단계로 동작 - Fetch > Decode > Execute

		Fetch - PC가 가리키는 메모리(RAM) 주소를 찾아가 해당 코드를 PC로 가져오는 작업

		Decode - Fetch하여 CPU Core 내부의 Latch에 잠시 저장된 코드를 어떤 명령어와 인자값으로 구성되어있는지 해석하는 작업 

		Execute - Decode 후 범용 레지스터에 저장되있는 인자값들을 실제 연산처리를 담당하는 ALU을 통해 실행하는 작업

	- CPU는 이 작업을 전원이 켜진 후 부터 전원이 꺼질 때 까지 무한반복

	- 이러한 작업을 순차적으로 진행하기위해 시간을 측정해야하고, 이때 시간측정에 사용되는 것이 클럭(Clock)

	- 보통 Execute까지 3~4 클럭정도가 소요되며, 이를 사이클(Cycle)이라 함

	- 그런데 AVR은 다른 프로세서들과 달리 하나의 명령어가 실행될 때 대부분 1클럭 밖에 걸리지 않는 ( Single Clock Cycle Execution ) 매우 빠른 CPU, Up to 16MIPS(Million Instruction Per Second) Throughput at 16MHz - 1초에 1600만개의 주파수가 발생하는 상황에서 최대 1600만개의 CPU 명령어 실행가능

	- 133 Powerful Instrtuctions - 다양한 명령어 사용가능







# 교수님 카페강의 3.5강 - AVR 프로세서 선택이유 

### CPU 표현공식

	- CPU = CPU Core(Architecture) + CPU Peripherals(Controllers)

- AVR 임베디드 소프트웨어 동작 흐름 - C언어 소스파일이 AVR 프로세서용 바이너리 실행코드인 HEX파일로 컴파일된 후 메모리에 loading 되어 Fetch > Decode > Execute 과정을 거쳐 CPU peripheral 내에 있는 특정 레지스터에 ALU 연산 결과값이 적용되면 그 결과로 CPU와 연결되어있는 주변장치가 제어됨

- 하드웨어를 소프트웨어로 제어 - 결국 능동소자내에 있는 레지스터값을 원하는대로 설정하는 것

### CPU Core와 CPU Peripheral에 있는 레지스터중 임베디드 관련 레지스터는 CPU Peripheral ( Controller ) 내에 있는 레지스터

	이유 -

		임베디드 시스템 ( 어느 특정목적만을 위해 비용적인 측면으로 가장 최적화시켜 개발시킨 시스템, 때문에 더이상의 시스템 업그레이드는 불가능 ) <-> 범용시스템

		임베디드 시스템은 어느 특정목정을 위해 만들어진 시스템, 임베디드 소프트웨어 역시 어느 특정장치를 제어하기 위해 만들어진 소프트웨어이기 때문

		따라서 임베디드 관련해서는 범용 레지스터 (Grand Purpose Register) 가 아닌 CPU Peripheral (Controller) 내에 있는 레지스터

		범용레지스터는 버퍼와같은 임시메모리로 사용되게 되어 특정동작을 제어하는 용도로는 사용되지않음 (값을 읽어오고 쓰는것과 값을 제어한다는 의미의 차이)

		CPU Peripheral 내의 레지스터들은 Special Function Register (SFR) 이라고 부름 - 임베디드 소프트웨어적으로 CPU는 SFR의 집합

		SFR은 크게 두가지로 구분됨 - 제어를 목적으로 설계된 CR (Control Register) / 제어상태를 확인하기위해 설계된 SR (Status Register)

- 프로세서 내부에는 세가지 메모리 - Flash, SRAM, EEPROM <- Program Memory와 Data Memory로 구분할 수 있음

- 메모리의 처리단위 구하는 법 => ( 메모리의 전체 용량 / 메모리 주소의 개수 ) , 메모리사이즈 = 2^n Byte ( n : Adress bit )

- 플래시 제외한 모든 메모리는 하드웨어적으로 8비트씩 읽고 씀 , 더 큰 데이터를 처리하게되면 8비트씩 나눠서 연속된 주소값에 차례대로 저장 (낮은 주소값에서 부터 저장 - Big Endian / 높은 주소값 부터 저장 - Little Endian), 대부분의 프로세서들은 Little Endian 방식으로 동작 (ARM, AVR등)
 
- 플래시 메모리는 하드웨어적으로 한 블럭씩 제어되며, 이 블럭 사이즈는 각 플래시마다 다름

- AVR 8비트 프로세서 DataFlash는 16비트씩 제어됨 , 16비트는 AVR명령어 사이즈와 같음
 
- Program Memory는 컴파일한 HEX코드가 저장되는 공간, Data Memory는 이 HEX코드가 실행되기 위해 필요한 메모리들

- AVR, ARM 같은 프로세서들은 모두 RISC 프로세서 , CISC / RISC 가장 큰 차이는 CPU 명령어 + 인자 (Operand) 사이즈가 고정적인가의 여부 

- RISC 프로세서는 사이즈가 고정적, 따라서 CPU Core 내부적으로 파이프라인 설계방식에 유리하여 Latch라는 공간이 비어있기만 하면 Pre-fetch (미리 메모리에 로딩하는 명령어 처리) 가 가능하게되어 코어의 연산처리능력 향상

- 따라서 대부분의 임베디드 시스템에 사용되는 프로세서들은 RISC가 많은편, 8비트 프로세서중엔 AVR, PIC

- JTAG - 최소 16비트 이상의 고속 CPU에서 디버깅을 위해 IEEE라는 표준기구에서 IEEE 1149.1 이라는 표준으로 정해놓은 규격의 이름 , 칩 내부의 기능검증에 사용 , 프로세서의 각 기능들을 Cell이라는 특별한 공간과 연결시켜 JTAG을 통해 '1'값을 Shift 시키며  잘못된 부분을 확인

- AVR에서의 Bootloader는 NonRTOS 에서의 시스템 부팅을 위한 로더가 아닌 Self-Programming 을 위해 사용되는 부분, 이때 Self-Programming 이란 플래시메모리에 실행코드를 AVR 스스로 구워넣는 작업. 

- 일반적으로 AVR HEX 파일은 ISP(In System Programming)에 의해 구워지게 됨. ISP 장비 필요

- 하지만 Bootloader HEX파일을 플래시메모리 뒤쪽 부분에 우선 ISP, JTAG를 통해 구워넣고, Fuse bit 설정에서 BOOTRST 설정을 해주면 Bootloader 펌웨어가 PC와 시리얼 통신으 통해 HEX 파일을 수신하여 자기 스스로 0번지부터 펌웨어를 굽게 됨 