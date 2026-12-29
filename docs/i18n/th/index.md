# ![](/icons/home.webp) ภาพรวม {#overview}

<!-- 
[[toc]]
::: tip
::: warning
::: danger Error
::: details
-->

::: tip เพิ่งเริ่มใช้ Nomad ใช่ไหม?
อ่านคู่มือ[เริ่มต้นใช้งาน](gettingstarted.md)ก่อนได้เลย
:::


## สารบัญ {#table-of-contents}

| เมนู                           | ไอคอน                         | คำอธิบาย                                        |
| :----------------------------: | :--------------------------: | :------------------------------------------------: |
| [ไฟล์](files.md)              | ![](/icons/open.webp)        | จัดการโปรเจกต์ ส่งออก นำเข้า และอื่น ๆ          |
| [ซีน](scene.md)              | ![](/icons/scene.webp)       | เพิ่มรูปทรงพื้นฐานใหม่และจัดการออบเจ็กต์ในซีน    |
| [โทโพโลยี](topology.md)        | ![](/icons/multires.webp)    | แก้ไขโทโพโลยีของโมเดล                     |
| [วัสดุ](material.md)        | ![](/icons/material.webp)    | วัสดุ (ระดับออบเจ็กต์)                            |
| [การแรเงา](shading.md)          | ![](/icons/sun.webp)         | วิธีจัดแสงให้ซีนของคุณ                         |
| [โพสต์โปรเซส](postprocess.md) | ![](/icons/postprocess.webp) | โพสต์โปรเซส (เอฟเฟกต์ภาพบนพื้นที่หน้าจอ)      |
| [พื้นหลัง](background.md)    | ![](/icons/image.webp)       | เปลี่ยนพื้นหลังและเพิ่มภาพอ้างอิง    |
| [กล้อง](camera.md)            | ![](/icons/camera.webp)      | การควบคุมและการโต้ตอบกับกล้อง                     |
| [ทรานส์ฟอร์ม](transform.md)      | ![](/icons/transform.webp)   | พิมพ์ค่าตำแหน่ง การหมุน และขนาดของออบเจ็กต์  |
| [วาดเส้น](stroke.md)            | ![](/icons/brush.webp)       | ปรับการตั้งค่าของเครื่องมือปัจจุบัน ลายเส้น การลดทอน... |
| [แรงกด](stroke.md#pressure)        | ![](/icons/pressure.webp)    | จัดการแรงกดของปากกา                 |
| [ลงสี](painting.md)	       | ![](/icons/paint.webp)       | การตั้งค่าการลงสีสำหรับเครื่องมือลงสี               |
| [สมมาตร](symmetry.md)        | ![](/icons/symmetry.webp)    | จัดการระนาบมิเรอร์ของเมชปัจจุบัน       |
| [การทำงาน](operation.md)      | ![](/icons/operation.webp)   | ทำให้เรียบ พอง ลงสีใหม่ หรือเบลอทั้งเมชในครั้งเดียว      |
| [เลเยอร์](layers.md)            | ![](/icons/layer.webp)       | จัดการเลเยอร์ของออบเจ็กต์ปัจจุบัน                  |
| [การตั้งค่า](settings.md)        | ![](/icons/cog.webp)         | ปรับแต่งวิวพอร์ต 3d                          |
| [อินเตอร์เฟซ](interface.md)      | ![](/icons/sliders.webp)     | ปรับแต่งอินเตอร์เฟซ                            |
| [เครื่องมือ](tools.md)              | ![](/icons/toolbox.webp)     | รายการเครื่องมือและแปรงทั้งหมด                     |
| [ประวัติ](history.md)          | ![](/icons/history.webp)     | จัดการสแต็กประวัติการเลิกทำ/ทำซ้ำ                 |
| [คำถามที่พบบ่อย](faq.md)                  | ![](/icons/faq.webp)         | คำถามที่พบบ่อย                         |
| [เคล็ดลับ](tips.md)                | ![](/icons/manual.webp)      | เคล็ดลับการทำงาน                                      |

## แหล่งเรียนรู้จากชุมชน {#community-resources}

บน Youtube มีวิดีโอสอน Nomad เยอะมาก นี่คือลิงก์ดี ๆ บางส่วน:

* [Dave Reed](https://www.youtube.com/@drugfreedave) - [คอร์สเร่งรัดสำหรับมือใหม่](https://www.youtube.com/watch?v=69m86ICy2Q4), [ตัวละครสไตล์คาวาอี้](https://www.youtube.com/watch?v=Jm18bkWsAW0)
* [Small Robot Studio](https://www.youtube.com/@SmallRobotStudio) - [Nomad สำหรับมือใหม่](https://www.youtube.com/watch?v=J644wXoTiww), [สมมาตรและมิเรอร์](https://www.youtube.com/watch?v=vw3qpp81rF0)
* [Glen Southern (SouthernGFX)](https://www.youtube.com/@SouthernGFX) - [ซีรีส์ Nomad สำหรับมือใหม่](https://www.youtube.com/watch?v=bEh0WxRoOmg), [ตอบคำถามของคุณ](https://www.youtube.com/watch?v=0Mj_yietOKI)
* [Nebenzu](https://www.youtube.com/@nebenzu) - [คอร์สทำตัวอักษร 3d](https://www.youtube.com/playlist?list=PLCfNFqVeOd4H1nZ3siMScEb7OdJS5lycY), [คอร์สเทคนิค](https://www.youtube.com/playlist?list=PLCfNFqVeOd4G8qlp5kvTAOKnPADt5OVnA)
* [DM Art classes](https://www.youtube.com/@dmartclasses8831) - [คู่มือมือใหม่ ตอนที่ 2: รูปทรงพื้นฐาน โทโพโลยี การแรเงา](https://www.youtube.com/watch?v=5VO0ZqyopGo)
* [Holger Schönischka (ProcreateFX)](https://www.youtube.com/@ProcreateFX/videos) - [เพิ่มเท็กซ์เจอร์](https://www.youtube.com/watch?v=BPw16T6Ayck) และคลังเคล็ดลับอีกมากมาย
* [Laurent Briere](https://www.youtube.com/@LaurentBRIERE) - [แปรงอัลฟ่าและเส้นโค้งการลดทอน](https://www.youtube.com/watch?v=LMom2pNzJXU)

ลองเข้าไปดูช่องของผู้สร้างเหล่านี้ด้วย พวกเขาลงวิดีโอสอนใหม่ ๆ อยู่เป็นประจำ
