[alsa pcm interface 원본](https://www.alsa-project.org/alsa-doc/alsa-lib/pcm.html)

***

# PCM (digital audio) interface

Although abbreviation PCM stands for Pulse Code Modulation, we are understanding it as general digital audio processing with volume samples generated in continuous time periods.

The analog signal is recorded via analog to digital converters (ADC). The digital value (de-facto a volume at a specific time) obtained from ADC can be further processed. The following picture shows a perfect sinus waveform:

![analog signal](https://www.alsa-project.org/alsa-doc/alsa-lib/wave1.gif)

Next image shows digitized representation:

![digital signal](https://www.alsa-project.org/alsa-doc/alsa-lib/wave2.gif)

As you may see, the quality of digital audio signal depends on the time (recording rate) and voltage resolution (usually in an linear integer representation with basic unit one bit).

The stored digital signal can be converted back to voltage (analog) representation via digital to analog converters (DAC).

**One digital value** is called **sample**. More samples are collected to frames (frame is terminology for ALSA) depending on count of converters used at one specific time. **One frame** might contain **one sample** (when only one converter is used - mono) or **more samples** (for example: stereo has signals from two converters recorded at same time). **Digital audio stream** contains **collection of frames** recorded at boundaries of **continuous time periods**.
```
sample: one digital value
frame: one or more samples 
       (예: for 2channels, one frame = 2 samples 각 채널당 하나의 sample을 포함함)
stream: collection of frames every certain periods  (일정 시간내의 frames)
```

# General overview
ALSA uses the ring buffer to store outgoing (playback) and incoming (capture, record) samples. There are two pointers being maintained to allow a precise communication between application and device pointing to **current processed sample** by hardware and **last processed sample** by application. The modern audio chips allow to program the transfer time periods. It means that the stream of samples is divided to small chunks. **Device acknowledges to application when the transfer of a chunk is complete.**
```
ALSA는 녹음 또는 재생할 데이터를 저장하기 위해 ring buffer를 사용한다.
ring buffer는 2가지 포인터를 갖는다.
* 현재 하드웨어에 의해 처리되고 있는 버퍼를 가리키는 포인터
* 현재 어플리케이션에서 처리하고 있는 버퍼를 가리키는 포인터
audio stream를 버퍼크기에 따라 전송할 수 있는데, 
전송이 완료되었을때 하드웨어에서 어플리케이션 레벨로 알림을 준다.

위 인터페이스를 통해 하드웨어와 어플리케이션간 정확한 커뮤니케이션을 할 수 있다.
```

# Transfer methods in UNIX environments
In the UNIX environment, data chunk acknowledges are received via **standard I/O calls** or **event waiting routines** (poll or select function). To accomplish this list, the asynchronous notification of acknowledges should be listed here. The ALSA implementation for these methods is described in the ALSA transfers section.
```
데이타를 받기위한 방법으로 I/O calls과 poll/selection을 이용한 event waiting routine이 있다.
asynchronous 방식으로 알림을 받는 방법을 아래에서 기술한다.
```

## Standard I/O transfers
The standard I/O transfers are using the **read **(see 'man 2 read') and **write **(see 'man 2 write') **C functions**. There are two basic behaviours of these functions - **blocked** and **non-blocked** (see the O_NONBLOCK flag for the standard C open function - see 'man 2 open'). **In non-blocked behaviour**, these I/O functions never stops, they return -**EAGAIN error code**, **when no data can be transferred** (the ring buffer is full in our case). **In blocked behaviour**, these I/O functions **stop and wait** until there is a room in the ring buffer (playback) or until there are a new samples (capture). The ALSA implementation can be found in the Read / Write transfer section.
```
I/O 방식을 이용한 전송은 read/write함수를 이용한다.
일반 C 함수를 사용하며, blocking방식과 nonblocking 방식이 있다. 
* nonblocking 방식: 전송될 데이타가 없을때 EAGAIN이라는 error를 리턴
* blocking방식: 
  - capture(녹음)을 위한 버퍼를 읽을때는 새로운 samples이 있을때까지 기다린다.
  - 재생시에는 쓰기 가능한 버퍼가 생길때까지 기다린다.
```

## Event waiting routines
The poll or select functions (see 'man 2 poll' or 'man 2 select' for further details) allows to receive requests/events from the device while an application is waiting on events from other sources (like keyboard, screen, network etc.), too. **snd_pcm_poll_descriptors** can be used to get file descriptors to poll or select on (note that wait direction might be different than expected - do not use only returned file descriptors, but handle events member as well - see snd_pcm_poll_descriptors function description for more details and snd_pcm_poll_descriptors_revents for events demangling). The implemented transfer routines can be found in the ALSA transfers section.
```
poll 또는 select 함수를 통해 알림을 받을 수 있다. snd_pcm_poll_descriptors 함수를 사용한다.
```

## Asynchronous notification
ALSA driver and library knows to handle the asynchronous notifications over the SIGIO signal. This signal allows to interrupt application and transfer data in the signal handler. For further details see the sigaction function ('man 2 sigaction'). The section Asynchronous mode describes the ALSA API for this extension. The implemented transfer routines can be found in the ALSA transfers section.
```
Async모드로 이벤트를 알려줄때, linux signal인 SIGIO 이용하여 알림을 준다.
```

# Blocked and non-blocked open
The ALSA PCM API uses a different behaviour when the device is opened with blocked or non-blocked mode. The mode can be specified with mode argument in snd_pcm_open() function. The blocked mode is the default (without SND_PCM_NONBLOCK mode). In this mode, the behaviour is that if the resources have already used with another application, then it blocks the caller, until resources are free. The non-blocked behaviour (with SND_PCM_NONBLOCK) doesn't block the caller in any way and returns -EBUSY error when the resources are not available. Note that the mode also determines the behaviour of standard I/O calls, returning -EAGAIN when non-blocked mode is used and the ring buffer is full (playback) or empty (capture). The operation mode for I/O calls can be changed later with the snd_pcm_nonblock() function.
```
snd_pcm_open 함수로 hardware open시에 block 또는 non block 모드를 설정한다. (default는 block모드이다.)
* block모드: read / write시 resource가 available할때까지 block된다. 
             (다른 application에 의해 사용된다면, 사용이 끝날때까지)
* non block 모드: 다른 application의해 사용되고 있으면, -EBUSY 에러, 
                  버퍼가 empty/full이면 -EAGAIN 에러 발생

snd_pcm_nonblock() 함수로 runtime에 모드를 변경할 수 있다.
```

# Asynchronous mode
There is also possibility to receive asynchronous notification after specified time periods. You may see the SND_PCM_ASYNC mode for snd_pcm_open() function and snd_async_add_pcm_handler() function for further details.
```
지정한 시간후에 async 알림을 받기위해, SND_PCM_ASYNC모드를 참고. (snd_async_add_pcm_handler 함수)
```

# Handshake between application and library
The ALSA PCM API design uses the states to determine the communication phase between application and library. The actual state can be determined using snd_pcm_state() call. There are these states:
```
snd_pcm_state 함수를 통해 정확한 buffer 상태를 알 수 있다.
```

### SND_PCM_STATE_OPEN
The PCM device is in the open state. After the snd_pcm_open() open call, the device is in this state. Also, when snd_pcm_hw_params() call fails, then this state is entered to force application calling snd_pcm_hw_params() function to set right communication parameters.
```
* snd_pcm_open함수를 디바이스를 열었을 때
* snd_pcm_hw_params() 함수로 하드웨어 파라미터 세팅이 잘못했을 때
```
### SND_PCM_STATE_SETUP
The PCM device has accepted communication parameters and it is waiting for snd_pcm_prepare() call to prepare the hardware for selected operation (playback or capture).
```
* snd_pcm_hw_params() 함수로 하드웨어 파라미터 세팅이 되었을때
* 위 함수로 파라미터 세팅후 snd_pcm_prepare() 함수 호출 전까지
```
### SND_PCM_STATE_PREPARED
The PCM device is prepared for operation. Application can use snd_pcm_start() call, write or read data to start the operation.
```
* snd_pcm_prepare() 함수 호출로 디바이스가 준비되었을때
* snd_pcm_start 함수를 호출하여 read 또는 write 를 시작할 수 있다.
```
### SND_PCM_STATE_RUNNING
The PCM device has been started and is running. It processes the samples. The stream can be stopped using the snd_pcm_drop() or snd_pcm_drain() calls.
```
* sample을 생산하고 있다.
* snd_pcm_drop 또는 snd_pcm_drain 함수를 통해 중단할 수 있다.
```
### SND_PCM_STATE_XRUN
The PCM device reached overrun (capture) or underrun (playback). You can use the -EPIPE return code from I/O functions (snd_pcm_writei(), snd_pcm_writen(), snd_pcm_readi(), snd_pcm_readn()) to determine this state without checking the actual state via snd_pcm_state() call. It is recommended to use the helper function snd_pcm_recover() to recover from this state, but you can also use snd_pcm_prepare(), snd_pcm_drop() or snd_pcm_drain() calls.
```
* capture시 버퍼가 차는 만큼 read (소비)하지 않아 버퍼가 full 된다. 
  read/write시에 -EPIPE 에러가 발생한다.
* snd_pcm_prepare/snd_pcm_drop/snd_pcm_drain함수를 통해 해당 상태를 복구할 수 있고,
  보다 쉬운 방법으로 snd_pcm_recover helper 함수를 통해 해당 상태를 복구 할 수 있다.
```
### SND_PCM_STATE_DRAINING
The device is in this state when application using the capture mode called snd_pcm_drain() function. Until all data are read from the internal ring buffer using I/O routines (snd_pcm_readi(), snd_pcm_readn()), then the device stays in this state.
```
* snd_pcm_drain함수를 호출했을때
* buffer 내 데이타가 모두 소진된후에도 해당 상태로 남아 있는다.
```
### SND_PCM_STATE_PAUSED
The device is in this state when application called the snd_pcm_pause() function until the pause is released. Not all hardware supports this feature. Application should check the capability with the snd_pcm_hw_params_can_pause().
```
* snd_pcm_pause 함수가 호출되었을때,
* 하드웨어에 따라 지원되지 않을 수 있다.
* snd_pcm_hw_params_can_pause 로 지원여부를 알 수 있다.
```
### SND_PCM_STATE_SUSPENDED
The device is in the suspend state provoked with the power management system. The stream can be resumed using snd_pcm_resume() call, but not all hardware supports this feature. Application should check the capability with the snd_pcm_hw_params_can_resume(). In other case, the calls snd_pcm_prepare(), snd_pcm_drop(), snd_pcm_drain() can be used to leave this state.
```
* Device 전원에 의해 suspend state로 진입한다.
* snd_pcm_resume 함수로 resume 시킬수 있다. (모든 하드웨어에서 지원하지 않는다.)
* snd_pcm_hw_params_can_resume 함수로 지원여부를 알 수 있다.
* 해당 상태에서 벗어나기 위한 다른 방법으로,
  snd_pcm_prepare(), snd_pcm_drop(), snd_pcm_drain() 를 활용 할 수 있다.
```
### SND_PCM_STATE_DISCONNECTED
The device is physicaly disconnected. It does not accept any I/O calls in this state.
```
* 물리적으로 디바이스가 제거되었을 때,
```

# PCM formats
The full list of formats present the snd_pcm_format_t type. The 24-bit linear samples use 32-bit physical space, but the sample is stored in the lower three bytes. Some hardware does not support processing of full range, thus you may get the significant bits for linear samples via snd_pcm_hw_params_get_sbits() function. The example: ICE1712 chips support 32-bit sample processing, but low byte is ignored (playback) or zero (capture). The function snd_pcm_hw_params_get_sbits() returns 24 in this case.
```
* 실제 setting한 format과 sample size가 하드웨어따라 다르게 설정될 수 있다.
* 최종 설정된 sample size를 확인하기 위해서는 snd_pcm_hw_params_get_sbits 함수를 사용한다.
```

# ALSA transfers
There are two methods to transfer samples in application. The first method is the standard read / write one. The second method, uses the direct audio buffer to communicate with the device while ALSA library manages this space itself. You can find examples of all communication schemes for playback in Sine-wave generator example. To complete the list, we should note that snd_pcm_wait() function contains embedded poll waiting implementation.
```
ALSA 에서 어플리케이션으로 데이타를 전달하는 방법으로 두가지 방법이 있다.
* read / write
* direct audio buffer (MMAP)
```

## Read / Write transfer
There are two versions of read / write routines. The first expects the interleaved samples at input (SND_PCM_ACCESS_RW_INTERLEAVED access method), and the second one expects non-interleaved (samples in separated buffers - SND_PCM_ACCESS_RW_NONINTERLEAVED access method) at input. There are these functions for interleaved transfers: snd_pcm_writei() snd_pcm_readi(). For non-interleaved transfers, there are these functions: snd_pcm_writen() and snd_pcm_readn().
```
* read/write 방식으로 두가지 방법이 있다.
  - interleaved: 각 체널별 sample이 하나의 버퍼에 모두 담겨 있다.
                예, 2채널경우 채널별 sample이 번갈아 가면 하나의 버퍼에 저장되어 있다. 
                버퍼저장된 형태: 
               | 샘플-1 (ch1) | 샘플-1 (ch2) | 샘플-2 (ch1) | 샘플-2 (ch2) | ....
  - non interleaved: 각 채널별로 하나의 버퍼에 sample 저장된다. 
                     2채널경우 2개의 buffer가 생성된다.
* 각 방식에 따라 다른 함수를 사용해야 한다.
  - interleaved: snd_pcm_writei / snd_pcm_readi
  - non interleaved: snd_pcm_writen / snd_pcm_readn
```

## Direct Read / Write transfer (via mmap'ed areas)
**Three kinds** of organization of ring buffer memory areas exist in ALSA API. Access **SND_PCM_ACCESS_MMAP_INTERLEAVED** has interleaved samples. Access **SND_PCM_ACCESS_MMAP_NONINTERLEAVED** expects continous sample areas for one channel. Access **SND_PCM_ACCESS_MMAP_COMPLEX** does not fit to interleaved and non-interleaved ring buffer organization.

There are **two functions** for this kind of transfer. Application can get an access to memory areas via **snd_pcm_mmap_begin()** function. This function returns the areas (single area is equal to a channel) containing the direct pointers to memory and sample position description in **snd_pcm_channel_area_t** structure. After application transfers the data in the memory areas, then it must be acknowledged the end of transfer via **snd_pcm_mmap_commit()** function to allow the ALSA library update the pointers to ring buffer. This kind of communication is also called "zero-copy", because the device does not require to copy the samples from application to another place in system memory.

If you like to use the compatibility functions in mmap mode, there are read / write routines equaling to standard read / write transfers. Using these functions discards the benefits of direct access to memory region. See the snd_pcm_mmap_readi(), snd_pcm_mmap_writei(), snd_pcm_mmap_readn() and snd_pcm_mmap_writen() functions. These functions use snd_pcm_areas_copy() internally.
```
* MMAP방식으로 접근하는 것에는 3가지 옵션이 있다.
  - SND_PCM_ACCESS_MMAP_INTERLEAVED
  - SND_PCM_ACCESS_MMAP_NONINTERLEAVED
  - SND_PCM_ACCESS_MMAP_COMPLEX
* MMAP 방식에서 read write를 위해 2가지 함수를 사용한다. (Zero-copy 방식)
  - snd_pcm_mmap_begin: snd_pcm_channel_area_t 구조체를 리턴한다. (현재 포인터 위치정보가 담겨있다.)
  - snd_pcm_mmap_commit: 메모리에 직접접근하여 작업을 마친후에 이를 시스템에 알려준다.
* MMAP 모드에서 일반적인 read/write 방식을 지원하는 함수가 잇다. (zero-copy 이점이 사라진다.)
  - snd_pcm_mmap_readi / snd_pcm_mmap_writei  또는 snd_pcm_mmap_readn / snd_pcm_mmap_writen
```

# Error codes
### -EPIPE
This error means xrun (underrun for playback or overrun for capture). The underrun can happen when an application does not feed new samples in time to alsa-lib (due CPU usage). The overrun can happen when an application does not take new captured samples in time from alsa-lib.
```
* 재생시: underrun 발생 (다음 재생할 sample이 없음)
* 녹음시: overrun 발생 (read를 하지 않아, 버퍼가 full)
```
### -ESTRPIPE
This error means that system has suspended drivers. The application should wait in loop when snd_pcm_resume() != -EAGAIN and then call snd_pcm_prepare() when snd_pcm_resume() return an error code. If snd_pcm_resume() does not fail (a zero value is returned), driver supports resume and the snd_pcm_prepare() call can be ommited.
```
* 드라이버가 suspend 되었다는 뜻.
* 해당 상황을 벗어나기 위해, loop를 통해 아래 내용을 반복한
    while ((err = snd_pcm_resume()) != -EAGAIN) {
       sleep()
    }
    if (err < 0) {
      if (snd_pcm_prepare() < 0) {
         // cannot recover
      }
    } else {
      // driver supports resume. do nothing (good to go)
    }
```
### -EBADFD
This error means that the device is in a bad state. It means that the handskahe between application and alsa-lib is corrupted.
```
* 어플리케이션과 alsa-lib간 handshake에서 문제가 발생하여 사용할 수 없는 상태
```
### -ENOTTY, -ENODEV
This error can happen when device is physically removed (for example some hotplug devices like USB or PCMCIA, CardBus or ExpressCard can be removed on the fly).
```
* Device가 제거되었음.  (녹음도중 usb mic등이 제거됨)
```

# Managing parameters
The ALSA PCM device uses two groups of PCM related parameters. The hardware parameters contains the stream description like format, rate, count of channels, ring buffer size etc. The software parameters contains the software (driver) related parameters. The communication behaviour can be controlled via these parameters, like automatic start, automatic stop, interrupting (chunk acknowledge) etc. The software parameters can be modified at any time (when valid hardware parameters are set). It includes the running state as well.
```
alsa 파라미터 정보
hardware param: stream 관련 정보를 set/get한다. 
                (e.g: format, rate, channels, ring buffer size)
software param: driver 관련 정보를 set/get한다. 소프트웨어 param은 언제든 재설정 가능하다.
```

## Hardware related parameters
The ALSA PCM devices use the parameter refining system for hardware parameters - snd_pcm_hw_params_t. It means, that application choose the full-range of configurations at first and then application sets single parameters until all parameters are elementary (definite).
```
system을 설정하기 위해 hardware param을 설정한다.
snd_pcm_hw_params_any 함수등을 사용하여 설정가능한 모든 configuration 정보를 읽어오고,
이후 각 항목별로 set하는 방식으로 진행한다.
```

### Access modes
ALSA knows about five access modes. The first three can be used for direct communication. The access mode SND_PCM_ACCESS_MMAP_INTERLEAVED determines the direct memory area and interleaved sample organization. Interleaved organization means, that samples from channels are mixed together. The access mode SND_PCM_ACCESS_MMAP_NONINTERLEAVED determines the direct memory area and non-interleaved sample organization. Each channel has a separate buffer in the case. The complex direct memory organization represents the SND_PCM_ACCESS_MMAP_COMPLEX access mode. The sample organization does not fit the interleaved or non-interleaved access modes in the case. The last two access modes describes the read / write access methods. The SND_PCM_ACCESS_RW_INTERLEAVED access represents the read / write interleaved access and the SND_PCM_ACCESS_RW_NONINTERLEAVED represents the non-interleaved access.
```
Device 에 접근하는 5가지를 종합하면 아래와 같다.
* SND_PCM_ACCESS_MMAP_INTERLEAVED
* SND_PCM_ACCESS_MMAP_NONINTERLEAVED
* SND_PCM_ACCESS_MMAP_COMPLEX
* SND_PCM_ACCESS_RW_INTERLEAVED
* SND_PCM_ACCESS_RW_NONINTERLEAVED
```

### Formats
The full list of formats is available in snd_pcm_format_t enumeration.


## Software related parameters
These parameters - snd_pcm_sw_params_t can be modified at any time including the running state.

### Minimum available count of samples
This parameter controls the wakeup point. If the count of available samples is equal or greater than this value, then application will be activated.
```
어플리케이션이 시작되는 시점을 제어할 수 있다.
설정된 minimum sample수 보다 같거나 크면 애플리케이션이 활성화 된다.
```

### Timestamp mode
The timestamp mode specifies, if timestamps are activated. Currently, only SND_PCM_TSTAMP_NONE and SND_PCM_TSTAMP_MMAP modes are known. The mmap mode means that timestamp is taken on every period time boundary. Corresponding position in the ring buffer assigned to timestamp can be obtained using snd_pcm_htimestamp() function.
```
TBD
```

### Transfer align
The read / write transfers can be aligned to this sample count. The modulo is ignored by device. Usually, this value is set to one (no align).

### Start threshold
The start threshold parameter is used to determine the start point in stream. For playback, if samples in ring buffer is equal or greater than the start threshold parameters and the stream is not running, the stream will be started automatically from the device. For capture, if the application wants to read count of samples equal or greater then the stream will be started. If you want to use explicit start (snd_pcm_start), you can set this value greater than ring buffer size (in samples), but use the constant MAXINT is not a bad idea.

### Stop threshold
Similarly, the stop threshold parameter is used to automatically stop the running stream, when the available samples crosses this boundary. It means, for playback, the empty samples in ring buffer and for capture, the filled (used) samples in ring buffer.

### Silence threshold
The silence threshold specifies count of samples filled with silence ahead of the current application pointer for playback. It is usable for applications when an overrun is possible (like tasks depending on network I/O etc.). If application wants to manage the ahead samples itself, the snd_pcm_rewind() function allows to forget the last samples in the stream.


# Obtaining stream status
The stream status is stored in snd_pcm_status_t structure. These parameters can be obtained: the current stream state - snd_pcm_status_get_state(), timestamp of trigger - snd_pcm_status_get_trigger_tstamp(), timestamp of last pointer update snd_pcm_status_get_tstamp(), delay in samples - snd_pcm_status_get_delay(), available count in samples - snd_pcm_status_get_avail(), maximum available samples - snd_pcm_status_get_avail_max(), ADC over-range count in samples - snd_pcm_status_get_overrange(). The last two parameters - avail_max and overrange are reset to zero after the status call.

## Obtaining stream state fast and update r/w pointer
The function snd_pcm_avail_update() updates the current available count of samples for writing (playback) or filled samples for reading (capture). This call is mandatory for updating actual r/w pointer. Using standalone, it is a light method to obtain current stream position, because it does not require the user <-> kernel context switch, but the value is less accurate, because ring buffer pointers are updated in kernel drivers only when an interrupt occurs. If you want to get accurate stream state, use functions snd_pcm_avail(), snd_pcm_delay() or snd_pcm_avail_delay().

The function snd_pcm_avail() reads the current hardware pointer in the ring buffer from hardware and calls snd_pcm_avail_update() then.

The function snd_pcm_delay() returns the delay in samples. For playback, it means count of samples in the ring buffer before the next sample will be sent to DAC. For capture, it means count of samples in the ring buffer before the next sample will be captured from ADC. It works only when the stream is in the running or draining (playback only) state. Note that this function does not update the current r/w pointer for applications, so the function snd_pcm_avail_update() must be called afterwards before any read/write begin+commit operations.

The function snd_pcm_avail_delay() combines snd_pcm_avail() and snd_pcm_delay() and returns both values in sync.

# Managing the stream state
The following functions directly and indirectly affect the stream state:

### snd_pcm_hw_params
The snd_pcm_hw_params() function brings the stream state to SND_PCM_STATE_SETUP if successfully finishes, otherwise the state SND_PCM_STATE_OPEN is entered. When it is brought to SETUP state, this function automatically calls snd_pcm_prepare() function to bring to the PREPARED state as below.

### snd_pcm_prepare
The snd_pcm_prepare() function enters from SND_PCM_STATE_SETUP to the SND_PCM_STATE_PREPARED after a successful finish.

### snd_pcm_start
The snd_pcm_start() function enters the SND_PCM_STATE_RUNNING after a successful finish.

### snd_pcm_drop
The snd_pcm_drop() function enters the SND_PCM_STATE_SETUP state.

### snd_pcm_drain
The snd_pcm_drain() function enters the SND_PCM_STATE_DRAINING, if the capture device has some samples in the ring buffer otherwise SND_PCM_STATE_SETUP state is entered.

### snd_pcm_pause
The snd_pcm_pause() function enters the SND_PCM_STATE_PAUSED or SND_PCM_STATE_RUNNING.

### snd_pcm_writei, snd_pcm_writen
The snd_pcm_writei() and snd_pcm_writen() functions can conditionally start the stream - SND_PCM_STATE_RUNNING. They depend on the start threshold software parameter.

### snd_pcm_readi, snd_pcm_readn
The snd_pcm_readi() and snd_pcm_readn() functions can conditionally start the stream - SND_PCM_STATE_RUNNING. They depend on the start threshold software parameter.

# Streams synchronization
There are two functions allowing link multiple streams together. In the case, the linking means that all operations are synchronized. Because the drivers cannot guarantee the synchronization (sample resolution) on hardware lacking this feature, the snd_pcm_info_get_sync() function returns synchronization ID - snd_pcm_sync_id_t, which is equal for hardware synchronized streams. When the snd_pcm_link() function is called, all operations managing the stream state for these two streams are joined. The opposite function is snd_pcm_unlink().

# Thread-safety
When the library is configured with the proper option, some PCM functions (e.g. snd_pcm_avail_update()) are thread-safe and can be called concurrently from multiple threads. Meanwhile, some functions (e.g. snd_pcm_hw_params()) aren't thread-safe, and application needs to call them carefully when they are called from multiple threads. In general, all the functions that are often called during streaming are covered as thread-safe.

This thread-safe behavior can be disabled also by passing 0 to the environment variable LIBASOUND_THREAD_SAFE, e.g.

`LIBASOUND_THREAD_SAFE=0 aplay foo.wav`

for making the debugging easier.


# PCM naming conventions
The ALSA library uses a generic string representation for names of devices. The devices might be virtual, physical or a mix of both. The generic string is passed to snd_pcm_open() or snd_pcm_open_lconf(). It contains two parts: device name and arguments. Devices and arguments are described in configuration files. The usual place for default definitions is at /usr/share/alsa/alsa.conf. For detailed descriptions about integrated PCM plugins look to PCM (digital audio) plugins.

## Default device
The default device is equal to plug plugin with hw plugin as slave. The defaults are used:

defaults.pcm.card 0
defaults.pcm.device 0
defaults.pcm.subdevice -1
These defaults can be freely overwritten in local configuration files.

Example:
```
default
```

## HW device
The hw device description uses the hw plugin. The three arguments (in order: CARD,DEV,SUBDEV) specify card number or identifier, device number and subdevice number (-1 means any).

Example:
```
hw
hw:0
hw:0,0
hw:supersonic,1
hw:soundwave,1,2
hw:DEV=1,CARD=soundwave,SUBDEV=2
```

## Plug->HW device
The plughw device description uses the plug plugin and hw plugin as slave. The arguments are same as for hw device.

Example:
```
plughw
plughw:0
plughw:0,0
plughw:supersonic,1
plughw:soundwave,1,2
plughw:DEV=1,CARD=soundwave,SUBDEV=2
```

## Plug device
The plug device uses the plug plugin. The one SLAVE argument specifies the slave plugin.

Example:
```
plug:mypcmdef
plug:hw
plug:'hw:0,0'
plug:SLAVE=hw
```

## Shared memory device
The shm device uses the shm plugin. The two arguments (in order: SOCKET,PCM) specify UNIX socket name (for example /tmp/alsa.socket) for server communication and server's PCM name.

Example:
```
shm:'/tmp/alsa.sock',default
shm:SOCKET='/tmp/alsa.sock',PCM=default
```

## Tee device
The tee device stores contents of a stream to given file plus transfers it to given slave plugin. The three arguments (in order: SLAVE,FILE,FORMAT) specify slave plugin, filename and file format.

Example:

tee:hw,'/tmp/out.raw',raw
File device
The file device is file plugin with null plugin as slave. The arguments (in order: FILE,FORMAT) specify filename and file format.

Example:

file:'/tmp/out.raw',raw
Null device
The null device is null plugin. This device has not any arguments.

Examples
The full featured examples with cross-links can be found in Examples section (see top of page):


Sine-wave generator
alsa-lib/test/pcm.c example shows various transfer methods for the playback direction.
Minimalistic PCM playback code
alsa-lib/test/pcm_min.c example shows the minimal code to produce a sound.
Latency measuring tool
alsa-lib/test/latency.c example shows the measuring of minimal latency between capture and playback devices.
Generated by   doxygen 1.8.1.1