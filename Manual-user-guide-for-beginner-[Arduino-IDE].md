### ดาวน์โหลด IDE
ดาวน์โหลดโปรแกรม [Arduino IDE](https://www.arduino.cc/en/software) ตาม OS ที่ใช้  
  
![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/Arduino_download.png)  

***

### ขั้นตอนการติดตั้งโปรแกรม  
![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/installIDE_01.png)  
  
![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/installIDE_02.png)  
  
![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/installIDE_03.png)  
  
รอโปรแกรมติดตั้งแสดงคำว่า **complete** ในขั้นนี้หากลงครั้งแรกโปรแกรมจะให้ install Driver ชิปให้ติดตั้งด้วย  
  
![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/installIDE_04.png)

***

### ดาวน์โหลดโคตจาก [GitHub](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO)
![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/Git_01.png)  
  
![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/Git_02.png)  

***

### ขั้นตอนการลง Library  
* หลังจากแตกไฟล์แล้วให้เปิดไฟล์ในโฟล์เดอร์ **KiTSUNE_Sokudo-ArduinoIDE**
> ให้ตรวจสอบ  `#include <LiquidCrystal_I2C.h>`  บรรทัดที่ 20 ว่าเป็นสีส้มหรือไม่ หากเป็นให้ข้ามขั้นตอนลง Library ได้เลย  

* ให้ไปที่แถบ `Sketch > Include Library > Manage Library` หรือใช้คีย์ลัด `Ctrl + Shift + I` และหา Library ตามรูปและกด `install`  
  
![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/IDE_01.png)

***

### Compile and upload 
ให้กดปุ่ม `✔ compile` และดูผลว่า terminal ได้ฟ้อง error หรือไม่ตามภาพ  
  
![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/IDE_03.png)  
  
ถ้าโชว์คำว่า `Done compiling` ถือว่าผ่าน  

ขั้นตอนการอัพโหลด เชื่อม USB ระหว่างบอร์ดและคอมพิวเตอร์และให้ไปตั้งค่า _บอร์ดที่ใช้_ และ _Port_ ของอุปกรณ์  
โดยไปที่แถบ **Tools** โดยเลือก
* **Board:** `"Arduino UNO"` _หรือบอร์ดชนิดอื่นที่รองรับ_
* **Port:** _สามารถดูได้ใน Device Manage หรือหากใช้บอร์ดที่มี Driver ตรงจะโชว์ Port พร้อมชื่อบอร์ด_
* กดปุ่ม `➡ upload` และรอจนกว่าจะขึ้น `Done Uploading...` ตามภาพ
  
![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/IDE_04.png)  
  
การเชค Port อุปกรณ์ไปให้ค้นหา `device manager > Ports(COM & LPT)`  
  
![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/PORT.png)  


วิธีการเลือกซื้อบอร์ด แนะนำให้ซื้อตัวที่มีชิป usb to serial ที่เป็นชิป mega16u2 ที่มีราคาสูงกว่า CH340 แทนเพราะจะใช้ง่ายกว่าไม่ต้องลง Driver เพิ่ม  
**ทั้งคู่สามารถใช้ได้เหมือนกัน** ต่างกันที่  
  
| ชิป | ลงไดร์เวอร์เพิ่ม | แสดงชื่อ Port |
|---|:---:|:---:|
| Mega16u2 | ❌ | ✔ |
| CH340 | ✔ | ❌ |

  
* ชิป mega16u2  
![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/Arduino_ATchip.jpg)  

* ชิป CH340  
![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/Arduino_ch340.jpg)  