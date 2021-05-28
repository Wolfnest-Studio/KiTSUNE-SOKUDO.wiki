### components
สามารถหาซื้อได้ตาม Lazada Shoppe หรือร้านขายอุปกรณ์ Arduino  
> [ร้านที่แนะนำ](https://www.allnewstep.com/)  
  
* Arduino uno
* Laser Detector Module
* Laser 5V
* LCD 2004 with LCD IIC module (สามารถซื้อแยกมาประกอบกันได้)
* Push button switch
* Jumper wire male - female

***

![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/diagarm.png)  
ในกรณีบอร์ด microcontroller ไม่มีช่อง IIC มาให้ ให้ต่อที่ pin analog  
> SDA = A4  
> SCL = A5  

***

### laser detector module pinout and install
ในการซื้อโมดูลบางร้านจะไม่ได้ประกอบตัว Transistor laser มาให้ ให้ติดตั้งตามรูป  
> [ข้อแนะนำ] ควรทำ hood บังเซ็นเซอร์ด้วยเพราะเซนเซอร์ทำงานในย่านความถี่ visible light ทำให้รบกวรการทำงานได้  
  
![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/LSD_Po.png)  
  
  
ส่วน pin out ของโมดูลตามภาพ หรือ จะ **ระบุไว้บนบอร์ด** เช่นกัน  
![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/LSD_Pin.png)

***

### LCD PINOUT
โมดูลที่ใช้จะใช้จอขนาด 2004 (20 ตัวอักษร 4 แถว) พร้อมโมดูล LCD to IIC โดยจะมีเขียนบนบอร์ดชัดเจน  
> แนะนำควรบบัดกรีขา `A0` เพื่อกำหนด address เป็น `0x26`  

![](https://github.com/Wolfnest-Studio/KiTSUNE-SOKUDO/blob/main/image/LABLE.jpg)  
  
หากตัวหนังสือมองไม่ชัดหรือไม่ขึ้นให้ปรับ contrast ที่ตัวต้านทานปรับค่าได้(สีฟ้า) จนกว่าตัวหนังสืออยู่ในระดับที่พอใจ