# ICS communication
How to communicate with robot with [Dual USB adapter](http://kondo-robot.com/product/02116)
![usb](img/usb.jpg)

# インストール (copied from 2017-semi)
ビルドするためにftdiパッケージが必要（自動でできそう）
```
$ sudo apt-get install libftdi-dev
```
実行するために近藤科学のUSBアダプタ（165c:0008）のruleファイルを記述するコマンド実行
```
sudo bash -c 'echo SUBSYSTEMS==\"usb\", ATTRS{idVendor}==\"165c\", ATTRS{idProduct}==\"0008\", MODE=\"0666\" > /etc/udev/rules.d/99-my-khr.rules'
```
やってることは、/etc/udev/rules.d/99-my-khr.rules を新規作成。内容は次の通り。
```
SUBSYSTEMS=="usb", ATTRS{idVendor}=="165c", ATTRS{idProduct}=="0008", MODE="0666"
```


# walker_kondo_driver catkin package
## launch files
### description.launch
loads the URDF of robot
### manual_joint_control.launch
exploits the [joint_state_publisher](http://wiki.ros.org/joint_state_publisher), which publishes joints via GUI to /joint_states. It uses the [`<remap>` tag](http://wiki.ros.org/roslaunch/XML/remap) in launch file to reroute it to command/joint_states instead.

## ros::spin() or ros::spinOnce() ???
ros::spin() enables smooth joint motion (receives rostopics more frequently??) but disable the main loop,

ros::spinOnce() achieves a jerky motion but the main loop is enabled and the sensor infos flow in.

wtf??

http://wiki.ros.org/roscpp/Overview/Callbacks%20and%20Spinning

![](img/tryspinning.gif)

-> ros::spin() effectively stops the program when it's called- an infinite loop that calls each callback function when appropriate. spinOnce() checks once to see if any callback functions should be called, and then just goes along on its way. Thus, spinOnce() can be implemented inside a while loop that's doing some other function. I thought that having spinOnce() was slowing the main loop down, but it was found that that wasn't the case(same slowness even when spinOnce() was deleted). 

## setting trim
the serrations on the servo axes and brackets sometimes don't line up optimally, and as a result when the servo is at "zero" position, the legs aren't completely straight. To solve this, first determine at which values the servos will be straight (by using manual_joint_control.launch, for example), then update the `trim_angles[]` in khr_utils.cpp. It will write the trim values to the RCB-4, then now it should be straight at center position.
![](img/trim.png)

# Looking at 2017-semi repo
## `2017-semi/kondo_driver/src/khr_driver.cpp`
This is the demo program that does nothing to the servos, but communicates with them. Il faut l'examiner prêcisément.

It still doesn't move... I'm guessing it's a problem about the servo's positions in the RAM...?

-> it was at least partly because I mistook the configuration of ICS communication speed! Also, the ICS id indexes were not what I was expecting. For SIO 1/2/3, the ICS id is (servo ID * 2) and for SIO 5/6/7, it's (servo ID * 2 + 1). I was lucky to have realized this, as I had one servo moving that  coincidentally had the appropriate index... Also, the initial bits registered in the user memory could only be initiated by reading from ROM, with copy_serial_servo_register_from_rom(). I kind of want to use set_serial_servo_register(), which doesn't read from ROM and you set your own values, but apparently that's not working... Anyway, I probably got most of it to work now. (IMG_5346.MOV)

cf: https://github.com/start-jsk/2017-semi/blob/master/hrpsys_kondo_iob/iob/iob.cpp

 send_servo_vector is better??
### ros topics
Publishes to:
* servo_state(sensor_msgs::JointState)
* joint_state(sensor_msgs::JointState)
* sensor_state(sensor_msgs::JointState)

Subscribes to:
* command/joint_state(sensor_msgs::JointState):
First sanitises the message with sanitiseJointState(), converts the angles specified in the msg into servo values with angle2servo()(which is defined in khr_utils.cpp), then calls upon all_servo_action() to move servos
* command/gain(sensor_msgs::JointState):
goes through a similar process as command/joint_state, to change the gains(what Kondo calls the "stretch"?) for servos.

Uses services:
* get_state

### functions
#### main()
1. set ROS stuff
1. kondo_init(ki)
1. init_servo()
1. while loop
1. end with kondo_close()

what's ros::spin() and ros::spin_once() ??

#### while loop
1. get servo positions
1. publish "servo state"(values from servos) and "joint state"(in radians) to their ROS topics
1. get sensor states


#### sanitiseJointState()
re-arranges the contents of Joint states based on their names. The order is defined inside this function, but it also uses a variable "KHR_DOF" defined elsewhere.

#### init_servo()
defined in khr_utils.cpp

#### jsCommandCallback(const sensor_msgs::JointState::ConstPtr& msg)
callback function for command/joint_state
1. sanitize message (message must contain all joints' info)
1. convert to servo angle values with angle2servo()
1. all_servo_action()


## `2017-semi/kondo_driver/src/rcb4.c`
 Seems to be partly taken from [libkondo4](https://github.com/galatasarayuniversity/libkondo4) on GitHub?
### functions
#### kondo_init(ki)
ki is a KondoInstance
```c
return kondo_init_custom(ki, RCB4_BAUD, RCB4_USB_VID, RCB4_USB_PID, INTERFACE_ANY, 0);
```
values are defined in rcb4.h
* Open / Initialize the KondoInstance
* Uses default parameters for baud, vid, and pid.
* This consists mainly of initializing and opening the USB adapter.
* Returns 0 if successful, error code otherwise.

#### kondo_init_custom()
As written in code:
* Open / Initialize the KondoInstance
* Accepts baud rate, vid, pid, and interface arguments
* This consists mainly of initializing and opening the USB adapter.
* baud: the baud rate - e.g. 115200
* vid: the USB vendor ID. See rcb4.h for some examples.
* pid: the USB product ID. See rcb4.h for some examples.
* interface: defined in ftdi.h. possible values:
*   INTERFACE_ANY, INTERFACE_A, INTERFACE_B, INTERFACE_C, INTERFACE_D
* Returns 0 if successful, error code otherwise.

uses the [ftdi library](https://www.intra2net.com/en/developer/libftdi/documentation/group__libftdi.html)
1. [assert(ki)](https://www.tutorialspoint.com/c_standard_library/c_macro_assert.htm):
 checks the contents, if FALSE, aborts program
1. ftdi_init(&ki->ftdic):
Initializes a ftdi_context, saves it in ki->ftdic
1. ftdi_set_interface(&ki->ftdic, interface):
Opens selected channels on a chip
1. ftdi_usb_open_desc_index(&ki->ftdic, vid, pid, NULL, NULL, index):
Opens the index-th device with the given vendor id, product id, description(NULL if not needed.) and serial(NULL if not needed.)
1. ftdi_set_baudrate(&ki->ftdic, baud)
1. ftdi_set_line_property(&ki->ftdic, BITS_8, STOP_BIT_1, EVEN)
1. kondo_ack(ki)
1. kondo_get_options(ki)

#### kondo_ack(KondoRef ki)
Ping the robot. ack is "a flag used in the Transmission Control Protocol (TCP) to acknowledge receipt of a packet".

writes [4, RCB4_CMD_ACK, RCB4_ACK_BYTE, kondo_checksum(ki, 3)] to ki->swap, and writes it to RCB4 by calling `kondo_trx(ki, 4, 4)` (send 4 and expect 4 in response). This is specified in the Command Reference Manual.

#### kondo_trx(KondoRef ki, int out_bytes, int in_bytes)
1. kondo_purge(ki):
purge the TX and RX serial buffers
1. kondo_write(ki, out_bytes)
1. kondo_read_timeout(ki, in_bytes, RCB4_RX_TIMEOUT)

#### kondo_write(KondoRef ki, int n)
Write n bytes from swap to kondo.
1. ftdi_write_data(&ki->ftdic, ki->swap, n)

#### kondo_get_servo_pos(KondoRef ki, UINT servo_idx)
return kondo_get_servo_data(ki, servo_idx, RCB4_SERVO_POS_OFFSET);

RCB4_SERVO_POS_OFFSET is 4
#### kondo_get_servo_data(KondoRef ki, UINT servo_idx, UINT offset)
sends MOV command, from RAM to COM, to address
```c
ram_addr = RCB4_ADDR_SERVO + (RCB4_SERVO_DATA_SIZE * servo_idx) + offset;
// RCB4_ADDR_SERVO is 0x90
// RCB4_SERVO_DATA_SIZE is 20
// offset defines which kind of data to get. The servo's current position is from byte 4 to 5.

// returns 04 | CMD | result (2 bytes) | SUM
```


### variables and such
#### KondoInstance
defined in rcb4.h
```c
typedef struct
{
	struct ftdi_context ftdic; // ftdi context
	UCHAR swap[RCB4_SWAP_SIZE]; // swap space
	char error[128]; // error messages
	UCHAR opt[RCB4_OPT_BYTES]; // option bytes
	int debug; // whether to print debug info
} KondoInstance;
```

## khr_utils.cpp
### functions
#### init_servo()
```c
int init_servo() {
  // set serial servo register
  for (int servo_num = 0; servo_num < 22; servo_num++ ) {
    if (servo_num == 1 || servo_num / 2 == 3 || servo_num / 2 == 5 || servo_num / 2 == 6)
      { continue; }
    unsigned short ram_addr = 0x0090 + (0x0014 * servo_num);
    copy_and_register_servo_register(ram_addr,  servo_num);
  }
  // set ics switch on
  return set_ics_switch(true);
}
```
what is `servo_num == 1 || servo_num / 2 == 3 || servo_num / 2 == 5 || servo_num / 2 == 6`???

-> probably, this is in order to ignore the ports that do not have servos attached. Boy, this is very setup-specific code...

0x0014 in decimals is 20. Each servo is controlled using a sequence of 20 bytes stored in the user RAM. The address of the head must be stored in a register in the system area. (cf. "RCB-4HV firmware reference")
#### copy_and_register_servo_register(unsigned short ram_addr, int servo_num)
copy_serial_servo_register_from_rom(ram_addr,servo_num)
#### copy_serial_servo_register_from_rom()
// windowsから一度ROMに書き込んでおくと設定がコピーできる。
// idが同じでポートが違うサーボを一つだけ動かすこともこれで可能になる。
```c
int copy_serial_servo_register_from_rom(unsigned short ram_addr, int servo_num) {
  unsigned long rom_addr = 0x00626 + (servo_num * 20);
  // ROS_INFO("rom_addr = %x", rom_addr);
  ki.swap[0]  = 11;                               // data size
  ki.swap[1]  = 0x00;                             // MOV
  ki.swap[2]  = 0x03;                             // ROM -> RAM
  ki.swap[3]  = (unsigned char)(ram_addr >> 0);   // RAM addr: lower byte
  ki.swap[4]  = (unsigned char)(ram_addr >> 8);   //           upper byte
  ki.swap[5]  = 0x00;                             // (fixed)
  ki.swap[6]  = (unsigned char)(rom_addr >>  0);  // ROM addr  0- 7 bit
  ki.swap[7]  = (unsigned char)(rom_addr >>  8);  //           8-15 bit
  ki.swap[8]  = (unsigned char)(rom_addr >> 16);  //          16-23 bit
  ki.swap[9]  = 20;                               // reply data size
  ki.swap[10] = kondo_checksum(&ki, 10);          // checksum
  return kondo_trx(&ki, 11, 4);
}
```
This is the "MOV" command for RCB-4HV. (cf. "RCB-4HV command reference manual")

This command means:
>> The size of the command is 11. Move data from ROM to RAM. Move to ram_addr, from rom_addr.

initial servo data is apparently saved within 0x00626 onwards... (cf. RCB-4HV programming manual)

#### set_ics_switch(bool val)
set_system_register(RCB4_SYS_RGST_ICS, val);
#### set_system_register(int bit_num, bool val)
// RCB4のRAMのシステムレジスタの指定したビットに値を書き込む。他のビットはそのまま。
// bit_num: 書き込みたいビット番号 (0~15)
// val:     書き込みたい値
// return <  0 : エラー
//        == 4 : 成功
//        other: バグ

## CMakeLists.txt
I have almost no idea what's going on here... Must learn about building (compiling?) programs...

## srv/GetState.srv
what is this??
The contents of this file is just
```srv
---
sensor_msgs/JointState joint_state
sensor_msgs/JointState sensor_state

```
