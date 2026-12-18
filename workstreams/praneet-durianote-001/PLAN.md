# Durianote — สมุดของคนสวน

**Workstream:** `praneet-durianote-001`
**State:** paused
**Execution lane:** single
**Plan revision:** 0.203
**Execution phase:** 41
**Execution state:** idle
**Parallelism:** none

## Goal

ไม่ลืมอดีต รู้ปัจจุบัน ทันอนาคต: ให้เจ้าของสวนที่ดูแลและสั่งคนงานเองจดงานหรือสิ่งที่เห็นด้วยคำของตัวเอง แล้วรู้ว่าแต่ละสวนทำอะไรไปกี่วัน ย้อนรายการยา/กลุ่มก่อนตัดสินใจ และกลับมาดูผลตามนัดของตัวเอง ไม่กำหนดวิธีทำสวนแทน ไม่บังคับจดทุกวันหรือสร้างรอบ/รุ่น/เรื่องก่อนเห็นประโยชน์

## Current agreement · revision 0.203 · แก้กรอบภาพมืดบนมือถือ

เจ้าของอนุมัติให้แก้ [กรอบภาพถ่ายตามรูปนี้](slices/34.md) ตรวจรุ่นแยก ขึ้น production และ merge ทั้งสอง PR ในรอบเดียว คงสิทธิ์ Pro การขายปกติ และพักงานอื่นตามเดิม

## Prior agreement · revision 0.202 · เปิดให้ลองยืนยันเส้นในสวน

เจ้าของรับหน้าจอ [ถ่ายตามรูปนี้](slices/34.md) และอนุมัติให้ตรวจแล้วเผยแพร่รุ่นยืนยันเส้นบน production ก่อนทดลองในสวนจริง คงสิทธิ์ Pro และการขายปกติ ตรวจรุ่นแยกก่อนเปลี่ยนโดเมนและตรวจเว็บจริงซ้ำ พักงานอื่นเหมือนเดิม

## Prior agreement · revision 0.201 · ยืนยันเส้นก่อนเล็ง

ปรับเฉพาะ [กล้องถ่ายตามรูปนี้](slices/34.md) ตามผลลองใช้ ให้เลือกเส้นบนภาพเดิมจนพอใจก่อนยืนยันและทำให้ระยะในภาพเล็งเทียบกับภาพที่ได้ง่ายขึ้น พักฟีเจอร์อื่นต่อ การเผยแพร่รอบถัดไปแยกจากการปรับหน้าจอ

## Prior agreement · revision 0.200 · แก้ปัญหาเล็งถ่ายซ้ำในสวน

จำกัดการแก้ให้เฉพาะ [กล้องถ่ายตามรูปเดิม](slices/34.md) ที่เจ้าของลองในสวนแล้วพบว่าภาพซ้อนบังจุดเล็ง ให้ใช้วิธี B บนเครื่องแล้วทดสอบกับรูปจริง ปล่อยเว็บ production หลังตรวจรุ่นแยก คงสิทธิ์ การขายปกติ และการพักฟีเจอร์อื่นตามเดิม รอผลภาคสนามก่อนขยายขอบเขต

## Prior agreement · revision 0.199 · พักการเพิ่มฟีเจอร์

จัดคิวให้ [Payment 8D](../praneet-durianote-payment-001/slices/8.md) เปิดขายปกติ และ [Marketing 1](../praneet-durianote-marketing-001/slices/1.md) เตรียม Reel ก่อน งาน 41 ไม่เปิดพัฒนาขนาน ทบทวนจากปัญหาที่กระทบการใช้งานจริง

## Prior agreement · revision 0.198 · เผยแพร่ประสบการณ์ใช้งานครั้งแรก

อนุมัติให้ตรวจและเผยแพร่เว็บ [41A–41E](slices/41.md) จาก main เมื่อผ่านเกณฑ์ โดยคง Lite และปิดรับเงิน ตรวจซ้ำที่โดเมนจริง แยกการชวนผู้ทดลองผ่าน Facebook ส่วนตัวของเจ้าของและการอนุมัติรับเงินวงจำกัดออกจากการเผยแพร่เว็บ

## Prior agreement · revision 0.197 · เลือกข้อมูลที่จะแชร์ทั้งช่วง

[41E](slices/41.md) ให้เจ้าของสวนลองแชร์ทั้งงานเดียวและหลายเดือนบน staging ตั้งแต่พบปุ่ม แชร์เฉพาะสิ่งที่เลือก จนถึงตรวจฝั่งคนรับ ก่อนกลับไปแผนเปิดขายและทดสอบกับชาวสวนจริง ไม่เผยแพร่ production หรือเปิดรับเงินจริงในรอบนี้

## Prior agreement · revision 0.196 · จดแล้วกลับที่เดิม

[41D](slices/41.md) บันทึกงานสำเร็จแล้วกลับหน้าที่เริ่มจด คงบริบทและแจ้งผลสั้น ๆ ทบทวนการกดกลับจากหน้าที่เกี่ยวข้องและลองบน staging ก่อนดำเนินขั้น 08

## Prior agreement · revision 0.195 · ใช้ staging หลักแห่งเดียว

[41D](slices/41.md) ให้ใช้ https://durianote-share-staging.vercel.app เป็นทางเข้าทดสอบหลักสำหรับสมุด ผู้รับลิงก์ Office และ Stripe Sandbox ทุกครั้ง จัดการทางกลับหลังล็อกอินและปลดชื่อเก่าหลังตรวจครบ คงข้อมูลเดิมและสถานะปิดขาย ไม่แตะ production

## Prior agreement · revision 0.194 · ตรวจ Office และลองรวมบน staging

อนุมัติ [41D](slices/41.md) เทียบรายงานกับข้อมูลที่เข้าเกณฑ์และกรณีทดสอบที่แยกจากผู้ซื้อ ทวน 41A–41C ทั้งบัญชีใหม่และเดิม รวมทางรับลิงก์ แยกผลจากการทดสอบจำลองกับการใช้งานจริง พาเจ้าของลองทีละขั้น ไม่เพิ่มการติดตาม ไม่เปิดรับเงิน และไม่เผยแพร่ production

## Prior agreement · revision 0.193 · ตรวจยอดและกลับมาจดต่อเมื่อส่งไม่สำเร็จ

อนุมัติ [41B และ 41C](slices/41.md) ต่อเนื่องบน staging ให้เห็นปริมาณกับหน่วยก่อนยืนยัน และรักษาร่างงานใหม่เมื่อการส่งสะดุดในแท็บเดิม แยกผลการบันทึกงานจากการส่งรูปและการไปลงค่าแรง ทดสอบด้วยข้อมูลแยกก่อน ให้เจ้าของลองทีละขั้น อนุญาตคืนข้อมูลผู้ทดสอบบน staging เฉพาะที่จำเป็นต่อการลอง ปิดรับเงินต่อและรอตัดสินใจแยกเรื่อง 41D กับ production

## Prior agreement · revision 0.192 · ทางเลือกเพิ่มคนงานก่อนจดครั้งแรก

[41A](slices/41.md) ชวนเพิ่มคนงานเมื่อมีสวนแล้ว กลับมาจดงานแรกที่สวนเดิมได้ทันที ย้ายสมุดค่าแรงจากเหนือวันที่เข้าเมนูทางลัดที่ผู้ใช้จัดเอง คงช่องทางเดิมในตั้งค่าและในงาน ตรวจซ้ำขั้น 04 บน staging แล้วรอเจ้าของก่อนไปขั้น 05 ขอบเขตการเผยแพร่และการรับเงินคงเดิม

## Prior agreement · revision 0.191 · ให้เจ้าของลองทีละช่วงบน staging

[Slice 41](slices/41.md) แบ่งตามผลที่คนสวนทำได้เป็น 41A–41D อนุมัติลงมือเฉพาะ 41A ตั้งแต่ Welcome ถึงพร้อมจดงานแรก รวมทดสอบและส่ง staging หยุดให้เจ้าของลองทีละขั้น แยกการอนุมัติขั้นถัดไปและการเผยแพร่จริง พักการพัฒนา Payment 8D ระหว่างนี้ คงปิดรับเงิน ส่วนเจ้าของหาผู้ซื้อได้ตามเดิม

## Prior agreement · revision 0.190 · จากสมุดกระดาษสู่การจดงานแรก

[Slice 41](slices/41.md) ให้ชาวสวนที่เพิ่งเปิด Lite จดงานวันนี้ได้เอง รู้ว่าจดลงสวนไหน และกลับมาหางานนั้นเจอ ตรวจเส้นทางเดิมก่อนเลือกจุดปรับ ทบทวนบน staging ก่อนแยกตัดสินใจขึ้น production พักฟีเจอร์ขั้นสูงไว้รอฟังผู้ใช้จริง

ใช้ [แผนการตลาดเดิม](../praneet-durianote-marketing-001/slices/2.md) สำหรับการสังเกตผู้ใช้ Lite และ [แผนรับเงิน](../praneet-durianote-payment-001/slices/8.md) สำหรับผู้ซื้อวงจำกัด แยกผลสองกลุ่มออกจากกัน การรับแผนนี้ครอบคลุมเฉพาะการวางแผน รอเจ้าของเลือกจังหวะเริ่ม Slice 41 โดยจัดคิวงานแอปแยกจาก Payment 8D

## Prior agreement · revision 0.189 · ปล่อย 37–40 โดยยังไม่เปิดขาย

นำค่าแรงรายวัน ป้ายวันนี้ การเตือนจดงานที่เลือกเปิดเอง และกดค้างจัดงานในไทม์ไลน์ขึ้น production บนฐาน Lite เดิม แยกคิวรายวันออกจากนัดสวนและคงสิทธิ์อุปกรณ์เดิม ลองส่งทดสอบเฉพาะเจ้าของ ตรวจแยกการตอบรับของผู้ให้บริการกับการเห็นบนจอจริง ตรวจยอดเดิมหลังเปลี่ยนฐานและทางถอย คงหน้าดู Pro แบบเร็ว ๆ นี้ พัก Payment 7, Stripe Live, โปรโมชั่นและการเตือนต่ออายุไว้

## Prior agreement · revision 0.188 · จัดงานจากแถวเดิมใน Slice 40

เจ้าของเลือกแบบกดค้างที่บันทึกแล้วเลือกสลับลำดับหรือย้ายระยะ ลากบนไทม์ไลน์จริงตาม [Slice 40](slices/40.md) ตรวจบน staging เท่านั้น พัก Payment 7 และ production ไว้ก่อน

## Prior agreement · revision 0.187 · ลองงานประจำรวมกันหลังจบ 40

เจ้าของให้ทำ 38 → 39 → 40 ตามเกณฑ์รายส่วนบน staging แล้วค่อยพาลองรวมกับ 37 ในรอบเดียวหลังจบ 40 ส่งหลักฐานรวมกันสำหรับตรวจรับ พัก Payment 7 และงดขึ้น production

## Prior agreement · revision 0.186 · ตรวจรับงานประจำทีละส่วนบน staging

เจ้าของรับกติกาของ 37–40 ตามลำดับด้านล่าง ให้เริ่มลงมือและทดสอบบน staging โดยเริ่มที่ค่าแรงข้ามแปลง ตรวจรับทีละส่วนก่อนเดินต่อ ใช้ฐานเดียวต่อวัน เปลี่ยนครึ่งวันเป็นเต็มวันเมื่อเลือกเอง ค่าพิเศษแยกจากฐาน ป้ายเตือนนับทั้งสมุด เตือนจดปิดไว้ก่อน ชวนเปิดครั้งเดียวหลังจดงานแรกและส่งเฉพาะเครื่องล่าสุดที่เลือกเปิด จัดงานได้ในวัน สวนและระยะเดียวกัน คง Payment 7 ไว้หลังงานชุดนี้

## Prior agreement · revision 0.185 · งานใช้ประจำก่อนซ้อมขาย

เจ้าของให้วางแผนแก้ค่าแรงรายวันข้ามแปลง เตือนเมื่อยังไม่ได้จด และจัดลำดับงานวันเดียวกัน ก่อนกลับไป [Payment 7](../praneet-durianote-payment-001/slices/7.md) รอบนี้อนุมัติการจัดลำดับและทำแผนเท่านั้น ข้อเสนอด้านล่างรอเจ้าของตัดสินใจก่อนลงมือ ใช้ Stripe Sandbox ตามแผน Payment ปัจจุบันแทนเงื่อนไข KGP ในข้อตกลงเดิม

เสนอให้ทำ 37 → 38 → 39 → 40 ตามลำดับใน staging โดยยึดรุ่นที่มี Payment 6 รวมอยู่ด้วย ตรวจรับทีละส่วนทั้ง Lite และ Pro รักษาโควตาคนงานและสวนเดิม ทุกงานยังเลือกจดหรือข้ามได้ ไม่เพิ่มระบบติดตามการตลาด ไม่เปิด Live และไม่ขึ้น production ในรอบนี้

- ทุก slice เก็บภาพผลจริงบน staging ทั้ง 320, 390, 1280 px และ 320 px ขยายข้อความ 200% ตรวจการอ่าน ปุ่ม 44 px การกดย้อนกลับ คีย์บอร์ด ลดการเคลื่อนไหว และไม่บังร่างที่ยังไม่บันทึก แยกหลักฐานจำลองออกจากมือถือจริง
- ตรวจสิทธิ์แยกสมุด ฝั่งผู้ใช้และเซิร์ฟเวอร์ ข้อมูลเดิมและการลบบัญชี ใช้บัญชีทดสอบ เปลี่ยนฐานข้อมูลเท่าที่จำเป็น มีวิธีหยุดส่วนใหม่และกู้กลับโดยไม่เสียงานหรือยอดจ่าย
- ก่อนคืนงานให้ Payment 7 ต้องทวนทางเข้า Lite → จดงาน → Pro และนัดสวนกับเตือนต่ออายุบนรุ่นรวม รายงานสิ่งที่ยังพิสูจน์ไม่ได้ให้เจ้าของตัดสินใจแยก ห้ามนับการเลื่อนลำดับหรือแตะเตือนเป็นการจดใหม่

## Prior agreement · revision 0.184 · เผยแพร่หน้าขายที่อัปเดต

เจ้าของอนุมัติให้นำ Welcome หน้า Pro และคำอธิบายสิทธิ์ในสมุดจาก [Slice 36](slices/36.md) ขึ้น production ยืนยันการเข้าจาก Welcome ภาพตัวอย่าง ตารางเปรียบเทียบ และสถานะ «เร็ว ๆ นี้» งาน Office รอทำต่อเมื่อ KGP ผ่านใน [workstream Payment](../praneet-durianote-payment-001/PLAN.md)

## Prior agreement · revision 0.183 · อธิบายเครื่องคำนวณและสิทธิ์ Pro ในหน้าขาย

เจ้าของให้ปรับ Welcome หน้า Pro และข้อความในสมุดให้ตรงกับผลิตภัณฑ์ที่ใช้ได้จริง ใส่ตัวอย่างเปลี่ยนขนาดถังและให้เห็นว่าข้อมูลใดกลับมาอ่านได้หลังลงบันทึก เทียบ Lite และ Pro โดยคงราคาและสถานะเปิดขายเดิม ตรวจหน้าจอจริงที่ขนาดมือถือ จอใหญ่ และเมื่อขยายตัวอักษร ตรวจเหตุผลที่ Office ต่างกันระหว่าง production กับ staging ตาม [Slice 36](slices/36.md) การเปิดโมดูลการเงินและการรับเงินจริงอยู่ใน [workstream Payment](../praneet-durianote-payment-001/PLAN.md)

## Prior agreement · revision 0.182 · เปิดเครื่องคำนวณอัตราผสมบน production

เจ้าของรับ Slice 36 หลังลองใช้ยอดและเปิดบันทึกย้อนหลังบนมือถือจาก staging แล้ว อนุมัติให้ปล่อยรุ่นที่ตรวจรับหลังตรวจความพร้อมของ production ตรวจสามทางเข้า สิทธิ์ Pro บันทึกย้อนหลัง และเส้นทางหลักหลัง deploy แล้วบันทึก closeout การเปิดรับเงินจริงเป็นงานแยก

## Prior agreement · revision 0.181 · ทำเครื่องคำนวณอัตราผสมบน staging

เจ้าของลองต้นแบบและอนุมัติให้ทำ [Slice 36](slices/36.md) ตาม UI ที่ตรวจแล้ว ใช้คำนวณและส่งยอดจากฟอร์มพ่นยาได้เฉพาะ Pro ตรวจครบสามทางเข้าและเปิดบันทึกจริงย้อนหลังได้บน staging ก่อนส่งให้เจ้าของลอง รอบนี้ยังไม่ขึ้น production

## Prior agreement · revision 0.180 · เครื่องคำนวณอัตราผสม

เจ้าของยืนยันให้ชั้นยาเป็นทางเข้าหลัก เพิ่มเครื่องคำนวณในตัวเลือกทางลัดของหน้า «วันนี้» และเปิดจากรายการในฟอร์มพ่นยาเพื่อใช้ยอดได้ พักเมนูเครื่องมือรวม รอบนี้ขอดู [ตัวอย่าง UI](review/mix-calculator-preview.html) กับ [Slice 36 และเกณฑ์ตรวจบน staging](slices/36.md) ก่อนอนุมัติลงมือทำฟีเจอร์

## Prior agreement · revision 0.179 · อธิบายสมุดค่าแรงบนหน้าขาย

เจ้าของอนุมัติให้ปรับ Welcome และหน้าขายให้เห็นการจดค่าแรง เงินเบิก และปิดรอบจ่าย พร้อมจำนวนคนงานหรือทีมที่ยังใช้งานใน Lite และ Pro ใช้ภาพหน้าจอแอปกับข้อมูลตัวอย่าง ตรวจหน้าจอจริงก่อนขึ้น production อยู่ใน [Slice 35](slices/35.md) การชำระเงินคงสถานะเดิม

## Prior agreement · revision 0.178 · เปิดสมุดค่าแรงบน production

เจ้าของรับผลทดสอบบน staging และอนุมัติให้เปิด [Slice 35](slices/35.md) บน production หลังตรวจความพร้อม ใช้เพดาน Lite 1 รายและ Pro 10 รายตามเดิม ตรวจสิทธิ์ สมุดค่าแรง และทางเข้าหลักก่อนบันทึกผล ระบบซื้อ Pro เป็นงานแยก

## Prior agreement · revision 0.177 · โควตาคนงานที่ใช้งานอยู่

เจ้าของยืนยัน Lite 1 รายและ Pro 10 ราย รวมทีมรับเหมาที่รับเงินรวมกันเป็นหนึ่งราย นับเฉพาะรายชื่อที่ใช้งานอยู่ หยุดใช้แล้วเพิ่มคนใหม่ได้และยังดูประวัติหรือปิดยอดเดิมได้ ตรวจ [Slice 35](slices/35.md) บน staging

## Prior agreement · revision 0.176 · ประวัติค่าแรงแบบแถวสั้น

ปรับ [Slice 35](slices/35.md) ให้ประวัติอ่านชื่อรายการ วัน และยอดได้ในแถวเดียวที่แตะเปิดรายละเอียดได้ เก็บตัวกรองเดิมและแบ่งหน้าละห้ารายการเพื่อจำกัดความยาวเมื่อข้อมูลเพิ่ม ย้อนจากรายละเอียดกลับหน้าที่เปิดค้างไว้

## Prior agreement · revision 0.175 · ยืนยันค่าแรงพร้อมบันทึกต้นทาง

ปรับ [Slice 35](slices/35.md) ให้หลังลงค่าแรงแล้วเห็นคนงาน ยอด และชื่อบันทึกที่ผูกไว้ เปิดงานต้นทางหรือกลับไปทำงานต่อได้ทันที เปิดฟอร์มลงรายการถัดไปเมื่อผู้ใช้เลือกเพิ่มอีกครั้ง

## Prior agreement · revision 0.174 · สมุดค่าแรง Lite และทางเข้าจากจดงาน

เจ้าของให้เปิดสมุดค่าแรงให้บัญชี Lite และ Pro ใช้ได้เลยโดยไม่มีขั้นเปิดใช้ Lite ลงรายการได้สำหรับคนงานหรือทีมที่ใช้งานอยู่หนึ่งราย Pro ใช้ได้หลายราย เพิ่มตัวเลือก «บันทึกแล้วไปลงค่าแรง» ในฟอร์มจดงานร่วม ข้อมูลงานบันทึกสำเร็จก่อนเปิดฟอร์มค่าแรง ทบทวน [Slice 35](slices/35.md) บน staging ก่อน

## Prior agreement · revision 0.173 · จ่ายค่าแรงเป็นรอบจากหน้าคนงาน

ปรับ [Slice 35](slices/35.md) ตามที่เจ้าของอธิบาย ให้บันทึกค่าแรงจากงาน แล้วให้คนงานเบิกหลายครั้งได้และจ่ายยอดรวมจากหน้าคนงาน เลือกจ่ายเต็มหรือหักยอดเบิกบางส่วนหรือทั้งหมดตามยอดที่หักได้ บันทึกวันที่ ยอด และช่องทางตามที่รู้ ตรวจบน staging ก่อน

## Prior agreement · revision 0.172 · ค่าแรงเริ่มจากงาน

ปรับ [Slice 35](slices/35.md) ตามที่เจ้าของลองบน staging ให้ลงค่าแรงและเข้ารอบจ่ายจากบันทึกงาน เพิ่มคนงานพร้อมเบอร์โทรและโน้ตตามต้องการจากฟอร์มของงานได้ และใช้ยอดกับตารางกรองประวัติในหน้าคนงาน ตรวจแนวปุ่มและเครื่องคิดเลขในหน้าที่เปลี่ยน

## Prior agreement · revision 0.171 · สมุดค่าแรง Pro

เจ้าของรับรูปแบบหน้าประวัติแบบย่อและอนุมัติ [Slice 35](slices/35.md) ให้ทำวงจรจริงหนึ่งรอบบน staging ตั้งแต่จดงานตามเดิม เปิดใช้สมุดค่าแรง ลงค่าแรงรายวันหรือยอดเหมาพร้อมเครื่องคิดเลข ลงเงินเบิก หักคืนเมื่อจ่าย และย้อนเปิดประวัติแยกตามรอบจ่ายหรือเดือน งานและข้อมูลค่าแรงอยู่คนละส่วน ข้อมูลค่าแรงใช้เฉพาะเจ้าของสมุด

## Prior agreement · revision 0.170 · ถ่ายตามรูปนี้จากรายละเอียดงาน

เพิ่ม [Slice 34](slices/34.md) ให้บัญชี Pro เปิดกล้องถ่ายตามรูปจากปุ่มใต้รูปแต่ละใบในรายละเอียดงาน กล้องและการเชื่อมคู่รูปใช้กลไกเดิม ตรวจจบจากกดใต้รูปจนถึงยืนยันบันทึกและเทียบรูปบน staging แล้วปล่อย production ตามที่เจ้าของอนุมัติ การเปิดรับชำระเงินเป็นงานแยก

## Prior agreement · revision 0.169 · สรุปงานสวนในสมุด ลิงก์แชร์ และหน้าขาย

เพิ่ม [Slice 33](slices/33.md) ให้คนสวนเลือกสองบันทึกในไทม์ไลน์ของสวนเดียว แล้วเห็นจำนวนงานและรายการที่ใช้ซ้ำในช่วงนั้นพร้อมแตะกลับไปดูรายการต้นทาง ให้ Pro เลือกแนบสรุปไปกับไทม์ไลน์ในลิงก์แชร์เดียว ผู้รับอ่านได้โดยไม่ต้องเข้าสู่ระบบ ตัวเลขสาธารณะเกิดจากชุดที่เจ้าของเลือกแชร์และรายละเอียดที่อนุญาต หน้า Welcome และหน้า Pro แนะนำสรุปงานสวนด้วยภาพของเจ้าของและของผู้รับลิงก์ เจ้าของอนุมัติให้ทำ checkpoint พัฒนา ตรวจบน staging และขึ้น production เมื่อผ่านเกณฑ์ งานระบบชำระเงินเดินใน workstream Payment

## Prior agreement · revision 0.167 · รายละเอียดที่แชร์ก่อน แล้วเติมบริบทให้ AI

เจ้าของให้แยกงานเป็นสองส่วนตรวจรับบน staging ทีละส่วน [Slice 31](slices/31.md) ปรับข้อมูลให้น้ำ พ่นยา และใส่ปุ๋ยที่ผู้รับเห็น พร้อมเลือกข้อมูลกับรูปในไทม์ไลน์ที่คัดช่วงมา ตรวจจบได้ด้วยลิงก์ที่ส่งให้เพื่อน [Slice 32](slices/32.md) ใช้ชุดข้อมูลที่เจ้าของเลือกจาก Slice 31 ต่อ ให้แนบคำถามไปกับลิงก์เดิม และให้ AI ที่เปิดหน้าได้อ่านคำถามกับเหตุการณ์โดยตรง มีข้อความพร้อมบริบทสำหรับกรณีที่เปิดหน้าไม่ได้

การตั้งพิกัด การ์ดอากาศ และ API อากาศใน [Slice 29](slices/29.md) และ [Slice 30](slices/30.md) ยังพัก การขาย Pro และการเปิดรับเงินจริงเดินแยก แผนนี้กำหนดเกณฑ์ตรวจรับบน staging ตามลำดับ 31 → 32 การเริ่มแต่ละ slice และการปล่อย production ใช้การอนุมัติแยก

## Prior agreement · revision 0.166 · แชร์เรื่องจากสวนพร้อมบริบทและคำถาม

เจ้าของให้พักการตั้งพิกัด การ์ดอากาศ และ API อากาศใน [Slice 29](slices/29.md) กับ [Slice 30](slices/30.md) เพื่อรักษาความเรียบของหน้าใช้งานและรอดูว่าคนสวนจ่าย Pro เพื่ออะไร แผนที่นำไปตรวจรับบน staging เริ่มที่ [Slice 31](slices/31.md) ให้เพื่อนอ่านรายละเอียดเวลา งานที่ทำ และขยายรูปที่เจ้าของเลือกส่ง ต่อด้วย [Slice 32](slices/32.md) ให้คัดลอกบริบทเดียวกันพร้อมคำถามสำหรับ AI จากปุ่มแชร์เดิม AI ค้นข้อมูลภายนอกตามคำถามได้เองเมื่อมีข้อมูลอ้างอิงพอ การขาย Pro และการเปิดรับเงินจริงเดินเป็นงานแยก การเริ่มพัฒนาแต่ละ slice และการปล่อย production รอการตัดสินใจแยก

## Prior agreement · revision 0.165 · ฝนรายแปลงและแชร์ไทม์ไลน์พร้อมบริบท

เจ้าของยืนยันให้เริ่มด้วยการวางพิกัดที่หาจากแผนที่ ให้การ์ดสวนตอบก่อนว่าวันนี้ฝนมีโอกาสตกช่วงไหนและประมาณเท่าไหร่ และให้เลือกแชร์รายละเอียดพ่นยา ให้น้ำ หรือใส่ปุ๋ยเป็นรายบันทึกเหมือนการเลือกรูป เพิ่มเวลาเริ่มทำจริงเป็นช่องไม่บังคับ ใช้ปุ่มแชร์เดิมและให้เลือกแนบคำถามสำหรับ AI ได้ วางแผนตรวจรับทีละส่วนบน staging ตาม [29 ฝนวันนี้](slices/29.md), [30 อากาศเทียบวันงาน](slices/30.md), [31 เวลาและรายละเอียดงานที่แชร์](slices/31.md) และ [32 แชร์อากาศและคำถามให้ AI](slices/32.md) รอบนี้อนุมัติให้อัปเดตแผนและ DoD เพื่อให้เจ้าของตรวจ การเริ่ม Slice 29 และการปล่อย production รอการตัดสินใจแยก

## Prior agreement · revision 0.164 · ช่องทางติดต่อสำหรับเปิด Lite

เจ้าของให้ใช้ชื่อผู้ติดต่อ Non และอีเมลที่ยืนยันไว้ในประกาศรอบนี้ และให้เดินหน้าสำรอง production เพื่อเปิด Lite ตาม 28E ใช้ข้อมูลติดต่อเท่าที่เจ้าของยืนยันและแนวทางเก็บข้อมูลตามข้อ 0.163 การยืนยันรายละเอียดชื่อและสถานที่ติดต่อของผู้ควบคุมสำหรับประกาศยังต้องทำต่อ

## Prior agreement · revision 0.163 · เปิด Lite ให้กลุ่มแรก

เจ้าของแจ้งว่าลองเส้นทาง staging แล้วและอนุมัติให้ตรวจความพร้อมและเปิด [28E ให้กลุ่มแรก](slices/28.md#lite-release-order) เมื่อผ่านเกณฑ์ ขอบเขตคือ Welcome, Lite, แชร์และ Office ฝั่งการใช้งาน คงสิทธิ์ Pro เดิมและปิดรับชำระเงิน ใช้ข้อความการเก็บข้อมูลตามการทำงานจริง ตรวจข้อมูลประกาศฉบับจริง การเข้าด้วย Google ฐานข้อมูลและจุดกู้คืนตามเกณฑ์ก่อนเปลี่ยนโดเมน

## Prior agreement · revision 0.162 · เรียงทางลัดหน้า «วันนี้»

เจ้าของอนุมัติให้ทำ [28D รอบทางลัดสี่ช่อง](slices/28.md#lite-timeline-menu-review) บน staging ให้แตะเปิด กดค้างลากสลับหรือย้ายลงช่องว่าง และแตะเลือกตำแหน่งผ่านโหมดแก้ไขได้ ลำดับใช้การบันทึกสมุดเดิม ส่งให้ตรวจรับก่อนตัดสินใจ 28E

## Prior agreement · revision 0.161 · แก้ชื่อระยะและย้ายงาน

เจ้าของให้เริ่ม [28D รอบแก้ชื่อระยะและย้ายงาน](slices/28.md#lite-timeline-menu-review) บน staging โดยแยก checkout จากจุดที่รับรอบแชร์แล้ว ย้ายเฉพาะการจัดกลุ่มและยืนยันกรณีวันอยู่นอกช่วง ชนขอบ หรือไม่แน่ชัด ส่วนทางลัดและ 28E ไปตามจุดตรวจถัดไป รายละเอียดในลิงก์แชร์รอฟีดแบ็กตาม closeout รอบแชร์

## Prior agreement · revision 0.160 · ลงมือแชร์ช่วงก่อน

เจ้าของอนุมัติให้ทำรอบแรกของ [เมนูไทม์ไลน์ 28D](slices/28.md#lite-timeline-menu-review) ให้เลือกสองปลายจากไทม์ไลน์จริง ตรวจตัวอย่าง และจัดการลิงก์จากสวนหรือเรื่องเดิม ส่งให้ตรวจรับบน staging ก่อนเริ่มรอบแก้ชื่อระยะ ย้ายงาน และเรียงทางลัด ส่วน 28E ต้องเคาะแยก

## Prior agreement · revision 0.159 · ตรวจแบบเมนูไทม์ไลน์ก่อนปล่อย Lite

เจ้าของให้ศึกษาและปรับแผน [แชร์จากไทม์ไลน์ เปลี่ยนชื่อระยะ ย้ายงาน และเรียงทางลัด](slices/28.md#lite-timeline-menu-review) เทียบพฤติกรรมลากวางกับ MuMate และส่งแบบเมนูให้ดูก่อนลงมือ งานนี้อยู่ใน 28D บน staging และต้องตรวจรับก่อนเคาะ 28E การลงมือในผลิตภัณฑ์รอเจ้าของตรวจแบบ

## Prior agreement · revision 0.158 · เก็บขนาดช่องจดเพิ่ม

เจ้าของให้เก็บช่อง «จดเพิ่ม» ที่ล้นกรอบฟอร์มในรอบเดียวกับจอแคบและงานแรก ตรวจว่าช่องพอดีกรอบและพิมพ์ต่อได้ที่ตัวอักษร 200% ตาม [เกณฑ์ตรวจ](slices/28.md#lite-first-work) ส่ง staging ก่อนเท่านั้น

## Prior agreement · revision 0.157 · จอแคบและงานแรกในสมุด Lite

เจ้าของให้แก้เฉพาะ [จอแคบเมื่อขยายตัวอักษร และทางเพิ่มสวนแรกถึงงานแรก](slices/28.md#lite-first-work) ทดสอบจาก Welcome ส่งภาพและผลตรวจบน staging แล้วสรุปสิ่งที่รอก่อนเปิด Lite ส่วน 28E รอการตัดสินใจแยก

## Prior agreement · revision 0.156 · หน้าเปิดสมุดและตรวจ UI ก่อนเปิด Lite

เจ้าของให้ปรับ [หน้าเปิดสมุดบน staging](slices/28.md#lite-login-composition) ให้เข้ากับ Welcome และเอาป้ายบนภาพออก พร้อมสำรวจจุดที่ยังดูดิบในหน้าหลักแล้วสรุปข้อเสนอให้พิจารณา งานแก้หน้าอื่นและการปล่อย 28E รอการตัดสินใจถัดไป

## Prior agreement · revision 0.155 · ปุ่ม Google ก่อนตรวจรับ Lite

เจ้าของให้ปรับปุ่ม Google ของหน้าสมุดและ Office ให้ใช้แบบเดียวกันตาม [เกณฑ์ปุ่ม 28D](slices/28.md#lite-google-button) ตรวจ responsive และส่งขึ้น staging ให้ลองก่อนสรุปทางไปเปิด Lite ส่วน 28E รอการอนุมัติปล่อย

## Prior agreement · revision 0.154 · 28C และ 28D บน staging

เจ้าของให้ทำ 28C และซ้อมปล่อย 28D ต่อเนื่องบน staging ตาม [เกณฑ์เดิม](slices/28.md#lite-release-order) ใช้ชุดปล่อย Lite เดียวทดสอบอายุสำเนา การพักผูกที่มากับบัญชี ทางสมัครและจดงาน และตรวจความเข้ากันได้ก่อนสรุปผลกับงานที่ต้องทำต่อ การปล่อยจริงเป็น 28E หลังตรวจรับชุดนี้

## Prior agreement · revision 0.153 · ซ้อมคำขอลบบัญชี 28B

เจ้าของให้ทำ 28B ตาม [ลำดับงานก่อนเปิด Lite](slices/28.md#lite-release-order) ใช้คำขอที่ยืนยันแล้วและบัญชีจำลองที่สร้างเฉพาะการซ้อมบน staging ให้หลักฐานว่ากระบวนการปิดสิทธิ์ ทำความสะอาดข้อมูล และตรวจบัญชีอื่นทำได้ครบตามขอบเขต แล้วรายงานสิ่งที่รอตัดสินใจก่อนเริ่มส่วนถัดไป

## Prior agreement · revision 0.152 · ตรวจรับรุ่น Lite ทีละส่วน

เจ้าของเลือกพักการผูกที่มาของลิงก์กับบัญชีสำหรับรอบเปิดจริง และให้ลบสำเนาที่เผยแพร่เมื่อปิดลิงก์หรือครบ 30 วันโดยเก็บต้นฉบับในสมุด ให้แสดง [ลำดับงานทั้งหมด](slices/28.md#lite-release-order) และเริ่ม 28A บน staging ให้เจ้าของลองก่อนเริ่มส่วนถัดไป การเปลี่ยน production อยู่ที่รอบปล่อยหลังตรวจรับ

## Prior agreement · revision 0.151 · ช่องทางข้อมูลส่วนบุคคลและคำขอลบบัญชีในรุ่น Lite

เจ้าของเลือกให้แสดงชื่อผู้ติดต่อ «Non» และใช้อีเมลเป็นช่องทางหลักสำหรับคำขอเกี่ยวกับข้อมูลส่วนบุคคล เสนอใช้ LINE «Praneet พันไม้» เป็นช่องทางเสริมเมื่อยืนยันลิงก์จริงแล้ว เจ้าของให้บันทึกแผนและตรวจว่าผู้ใช้ลบบัญชีของ Durianote ได้หรือยัง [เกณฑ์หน้าและการจัดการคำขอ](slices/28.md#lite-privacy-and-account-deletion) เป็นข้อเสนอสำหรับทดสอบบน staging ขอบเขตสถิติและวิธีเก็บสำเนาที่แชร์รอคำตัดสิน

## Prior agreement · revision 0.150 · เปิด Lite เมื่อผ่านการตรวจและไม่มีเรื่องรอเจ้าของตัดสินใจ

เจ้าของให้ขึ้น production ได้เมื่อผ่านการตรวจและไม่มีเรื่องที่ต้องเคาะ ให้ตรวจด้วยบัญชีเจ้าของผ่านเบราว์เซอร์ แล้วบันทึกผล ขอบเขตที่เตรียมคือ Welcome, Lite และลิงก์แชร์บนโดเมนหลัก คงสิทธิ์ Pro เดิม และพักการซื้อ โปรโมชัน และการชำระเงิน [แผนและเกณฑ์ตรวจรับ](slices/28.md#lite-release-preflight) กำหนดจุดที่ยังต้องตัดสินใจและวิธีพิสูจน์ก่อนเปลี่ยนระบบจริง

## Prior agreement · revision 0.149 · เตรียมตรวจรับ Lite และลิงก์แชร์ก่อนเปิดจริง

เจ้าของขอให้ตรวจความเข้ากันได้ของรุ่น staging กับ production และบันทึกทางเลือกก่อนอนุมัติการเปลี่ยนระบบจริง ข้อเสนอคือเปิด Welcome, Lite และลิงก์แชร์บนโดเมนหลัก ให้สิทธิ์ Pro เดิมใช้ต่อ และพักการซื้อ โปรโมชัน และการชำระเงินไว้ระหว่างรอ Omise Live ขอบเขต Office ระบบฐานข้อมูล วิธีทดสอบ และเรื่องที่เจ้าของต้องเคาะอยู่ใน [แผนตรวจรับการเปิด Lite](slices/28.md#lite-release-preflight) การเปลี่ยน production รอคำสั่งเจ้าของแยก

## Prior decision · revision 0.148 · อ่านล่าสุดก่อนและเทียบช่วงในลิงก์แชร์

เจ้าของเลือกให้ [Slice 28](slices/28.md) แสดงบันทึกล่าสุดในลิงก์ก่อน แล้วไล่ย้อนตามวันจริง แสดงวันแรกถึงล่าสุดของชุดที่แชร์ด้านบน และวางเลขวันสั้น ๆ ระหว่างบันทึกที่ติดกัน แตะเทียบสองจุดเพื่อไฮไลต์ทั้งคู่และให้เส้นสีต่างเชื่อมทั้งสองจุดขนานกับเส้นเดิม ใช้รูปแบบเดียวกันในหน้าผู้รับและหน้าตัวอย่างก่อนแชร์ ขึ้น staging ให้เจ้าของลอง

## Prior decision · revision 0.147 · แชร์ลิงก์ให้เปิดอ่านก่อนเข้าสมุด

เจ้าของให้ทำ [Slice 28](slices/28.md) ต่อบน staging โดยแชร์ได้ทั้งจากหน้าไทม์ไลน์เฉพาะเรื่องและจากบันทึกที่จดไว้แยกกัน ผู้รับเปิดอ่านจากลิงก์ได้ก่อนล็อกอิน ใช้สำหรับส่งเรื่องไปปรึกษาเพื่อนหรืออาจารย์ งานภาพนิ่งสำหรับโพสต์เก็บไว้รอบถัดไป

## Prior decision · revision 0.146 · แชร์ไทม์ไลน์เป็นลิงก์ก่อน

เจ้าของเลือกให้ [Slice 28](slices/28.md) เริ่มจากลิงก์ที่แชร์บันทึกหลายรายการหรือเลือกช่วงวันที่ในเรื่องเดียวกันได้ ตรวจตัวอย่างก่อนส่ง ใช้ปกแบรนด์กลาง และให้ลิงก์หมดอายุ 30 วันหรือปิดก่อนกำหนดได้ ส่งแผนและ DoD บน staging ให้เจ้าของตรวจก่อนเริ่มพัฒนา

## Prior decision · revision 0.145 · พัก Slice 27 และคุยเรื่องแชร์ต่อ

เจ้าของให้พัก [Slice 27](slices/27.md) และเก็บไอเดียพับไทม์ไลน์ตามรอบทำสวนข้ามปีไว้พิจารณาภายหลัง เรื่องถัดไปสำหรับคุยคือ [Slice 28 · แชร์เรื่องที่กำลังตามให้เพื่อนดู](slices/28.md) การเริ่มทำรอคำสั่งแยก

## Prior decision · revision 0.144 · เทียบยา ตามรอยเน่าที่โคนต้น และเปิดงานจากหมุด

ขณะทำ Slice 26 เจ้าของให้เปลี่ยนเคสและคู่ภาพใน 02 เป็นรอยเน่าที่โคนต้น ใช้เรื่องเดียวกันต่อถึงหมุดใน 03 เดินตามลำดับการลองกดและส่ง staging ตามที่อนุมัติไว้ [เกณฑ์ปรับเคส](slices/26.md#same-trunk-comparison)

## Prior decision · revision 0.143 · เทียบยา เทียบดอก และเปิดงานจากหมุด

เจ้าของให้ทบทวนและอัปเดตแผน Slice 26 ให้ Welcome กลับมาใช้บรรยากาศแบบรุ่นก่อน โดยให้ 01 เห็นรายการยาสองครั้งตั้งแต่เปิด 02 ลองเทียบดอกกิ่งเดิมบนไทม์ไลน์ และ 03 ใช้การ์ด «ปักไว้ดูต่อ» เป็นทางกลับไปหาบันทึก [ข้อเสนอและเกณฑ์ตรวจรับบน staging](slices/26.md#welcome-timeline-and-pins) เจ้าของให้สรุปแผนก่อนเริ่มแก้ผลิตภัณฑ์

## Prior decision · revision 0.142 · ให้ Welcome ทั้งสามบทตรงกับสมุด

เจ้าของให้ปรับบท 01–03 และ FAQ ราคาใน Slice 26 ให้ใช้ลำดับและหน้าตาของสมุดปัจจุบัน วางเคสตาดอกในบท 02 และเล่าต่อด้วยการนัดถ่ายกิ่ง B ในบท 03 ส่งเฉพาะ staging พร้อมภาพมือถือ [เกณฑ์ตรวจรับ](slices/26.md#welcome-three-stories)

## Prior decision · revision 0.141 · ย้อนดูเรื่องในสวนและส่งให้เพื่อนดู

ทำต่อใน Durianote เดิมตามลำดับ ให้คนเห็นคุณค่าของการจดวัน เก็บรูป และเปิดเรื่องเดิมกลับมาดู เริ่มจาก [26. ตามตาดอกหลังให้น้ำ](slices/26.md) ต่อด้วย [27. ตามโรคหรือแผลต้นด้วยรูป](slices/27.md) บน Welcome แล้วพิสูจน์ [28. แชร์เรื่องที่กำลังตามให้เพื่อนดู](slices/28.md) จากสมุดจริง ใช้เคสตาดอกเป็นตัวอย่างส่งจากสมุดถึงเพื่อนเริ่มจดเอง แนวนี้แทนข้อเสนอเดิมที่เริ่มจากการ์ดบอกอายุรุ่นดอก

ส่งแต่ละ slice ให้เจ้าของลองบน staging พร้อมลิงก์และหลักฐานการตรวจรับ เจ้าของให้บันทึกแผนรอบนี้ การเริ่มทำแต่ละ slice รอคำสั่งเจ้าของ งานเปิดขายจริงและการเผยแพร่ production ต้องมีคำสั่งแยก

## Prior decision · revision0.140 · จาก Welcome และสมุดถึงชำระเงิน

ใช้สองแพ็ก Lite ฟรีและ Pro 99 บาทต่อเดือน ออกแบบให้คนเริ่มใช้ฟรีหรือซื้อจาก Welcome, สมุด และลิงก์โปรโมชันได้ โดยทุกทางใช้หน้าตรวจราคาและคำสั่งซื้อเดียวกัน [เส้นทางและเกณฑ์ตรวจรับบน staging](slices/25.md#welcome-upgrade-flow) เจ้าของให้บันทึกแผนรอบนี้ ส่วนการลงมือในผลิตภัณฑ์รอคำสั่งแยก

## Prior decision · revision0.139 · เมนูชำระเงินใน Office 25E

[ยอดจ่ายสำเร็จ ค้นคำสั่งซื้อ ตรวจสถานะ และทบทวนหน้าลูกค้าบน staging](slices/25.md#office-payments)

## Prior decision · revision0.138 · ชำระ PromptPay ในระบบทดสอบ 25E

[ขอบเขต staging และเกณฑ์ยืนยันเงินกับสิทธิ์ Pro](slices/25.md#promptpay-sandbox)

## Prior decision · revision0.137 · ข้อเสนอ SUAN50 และคำสั่งซื้อ 25D

[กติกา SUAN50 และเกณฑ์ทดสอบบน staging](slices/25.md#suan50-order)

## Prior decision · revision0.136 · ที่มาของสมาชิก 25C

[ขอบเขตที่มาสมาชิกบน staging](slices/25.md#member-sources)

## Prior decision · revision0.135 · กราฟการกลับมาใช้ 25B

[ขอบเขตกราฟและฐานเปรียบเทียบ](slices/25.md#retention-chart)

## Prior decision · revision0.134 · จากการจดสวนถึงผลของโปรโมชัน

[ลำดับงาน 25A–25F และเกณฑ์ตรวจรับ](slices/25.md#marketing-measurement) · [หน้าจอ เส้นทางกด และเกณฑ์ตรวจ UI บน staging](slices/25.md#office-ui-acceptance)

## Prior decision · revision0.132 · ร่างส่วนกลางใน Ops staging

[เกณฑ์ตรวจร่างส่วนกลาง](slices/25.md#shared-draft)

## Prior decision · revision0.131 · ร่างโพสต์ SUAN50

[ภาพโปรโมตและเกณฑ์ทดสอบร่าง](slices/25.md#promo-art)

## Prior decision · revision0.130 · Office Showcase สี่หน้า

[ขอบเขตและเกณฑ์ลองบนมือถือ](slices/25.md#office-four)

## Prior decision · revision0.129 · Durianote Office บนงบเดิม

[ลำดับงาน เกณฑ์ตรวจรับ และเงื่อนไขค่าใช้จ่าย](slices/25.md#lean-office)

## Prior decision · revision0.128 · เตรียมการตลาดก่อน broadcast

[รายงานคลิป การแชร์ หน้าขาย และร้านผู้สนับสนุน](slices/25.md#pre-broadcast)

## Prior decision · revision0.127 · ปิดรอบปรับหน้าจอและจัดลำดับก่อนเปิดตัว

ใช้ [เกณฑ์ทดลองฟรี วัดผล และเปิดขาย](slices/25.md#launch-gates) และอ้าง Slice 24 สำหรับการรับเงิน

## Prior decision · revision0.126 · บัญชีและสิทธิ์รูปติดตามสวน

[ปล่อยหน้าบัญชีและสิทธิ์บน production](slices/25.md#profile-production)

## Prior decision · revision0.122 · ความพร้อมก่อนโปรโมท

ปิดขอบเขตงาน redesign และใช้เกณฑ์ [ก่อนปล่อยคลิปและก่อนเปิดขาย](slices/25.md#promotion-readiness) สำหรับรอบถัดไป

## Prior decision · revision0.121 · ใช้ Showcase กับสมุดจริงทั้งชุด

นำชุดหน้าจอที่ตรวจแล้วเข้าสู่สมุดที่ล็อกอินบน staging และ production โดยตรวจข้อมูลรุ่นเดิมก่อนและหลังปล่อย [เกณฑ์รับงาน](slices/25.md#live-orchard)

## Prior decision · revision0.120 · นำแบบจาก Showcase ไปใช้ในแอป

ใช้ Showcase เป็นแบบอ้างอิงสำหรับงาน implementation และตรวจพฤติกรรมเดิมคู่กับหน้าตา [เกณฑ์รับงาน](slices/25.md#implementation-baseline)

## Prior decision · revision0.119 · รูปและเมนูบนมือถือ

[เกณฑ์ตรวจ](slices/25.md#mobile-photos)

## Prior decision · revision0.118 · เส้นระยะต่อเนื่อง

ตรวจการเชื่อมระยะ งาน และเรื่องติดตามตอนกางบนมือถือ [เกณฑ์ตรวจ](slices/25.md#open-phase)

## Prior decision · revision0.117 · ทางลัดเมื่อเต็มและภาพขวด

ใช้ทางแก้ไขเดิมทุกจำนวนช่อง และใช้ปุ่มรูปชุดเดียวกับฟอร์มจดงาน [เกณฑ์ตรวจ](slices/25.md#slots-and-bottles)

## Prior decision · revision0.116 · เส้นระยะและเรื่องที่ตาม

กางเรื่องต่อเนื่องในระยะและเปิดประวัติข้ามระยะได้จากตำแหน่งเดียวกัน [เกณฑ์ตรวจ](slices/25.md#phase-threads)

## Prior decision · revision0.115 · เลือกทางลัดจากหน้าแรก

เรียงวันที่ ค้นหา และหมุดตามลำดับ เปิดปฏิทินแยกหน้า เลือกวิดเจ็ตจากช่องว่าง ตรวจจากภาพมือถือที่เรนเดอร์จริง [เกณฑ์ตรวจ](slices/25.md#home-priority)

## Prior decision · revision0.114 · ปักทางลัดจากจุดใช้งาน

ทดสอบช่องทางลัดสี่ช่อง การ์ดสวนขนาดกระชับ และไทม์ไลน์บนมือถือ [เกณฑ์ตรวจ](slices/25.md#shortcut-slots)

## Prior decision · revision0.113 · เก็บพฤติกรรมเดิมเมื่อปรับดีไซน์

ให้ Showcase เรียกหน้าทำงานของแอปจริงกับข้อมูลสมมติ ทดสอบเส้นทางเดิมจากการ์ดสวนถึงบันทึกรุ่น ไทม์ไลน์รายระยะ และหน้าจด ก่อนนำดีไซน์ไปใช้ในสมุดหลัก ชั้นยาและวิดเจ็ตเพิ่มบนเส้นทางเหล่านี้ [เกณฑ์ตรวจ](slices/25.md#journal-parity)

## Prior decision · revision0.112 · ทดลองเส้นทางข้อ 2–7 ร่วมกัน

ให้ตรวจรับดีไซน์ทั้งหกส่วนด้วยข้อมูลสมมติใน Showcase เดียวบน staging ก่อนนำไปเชื่อมหน้าทำงาน [เกณฑ์ตรวจ](slices/25.md#connected-showcase)

## Prior decision · revision0.111 · ตรวจอัตลักษณ์ใน Showcase ก่อน

เริ่มช่วงแรกของ redesign ภายใน Slice 25 ให้เจ้าของดูโลโก้ทุเรียนพูทองและไอคอนงานสวนที่ขนาดใช้งานจริงบน staging ก่อนทบทวนการ์ดหน้าแรก [เกณฑ์ตรวจช่วงแรก](slices/25.md#brand-showcase)

## Prior decision · revision0.110 · ชั้นยาถึงบันทึกพ่นยา

ให้ชั้นยาเป็นทางเข้าหลัก เลือกยาหลายรายการแล้วเปิดฟอร์มพ่นยาเดิม เลือกสวนอย่างชัดเจนก่อนบันทึก ทบทวนหน้าแรก ทางลัด และฟอร์มเป็นเส้นทางเดียวใน [Showcase ของ Slice 25](slices/25.md#shelf-to-spray)

## Prior decision · revision0.109 · ไทม์ไลน์เรื่องที่จดต่อและหน้าเทียบรูป

ยึดภาพสองหน้ากับทางกดตาม [Slice 25](slices/25.md#story-photo-review) เก็บเป็นชุดเดียวกับหน้าแรกและหมุดสำหรับตรวจใน Showcase หลังคุยหัวข้อออกแบบที่เหลือ

## Prior decision · revision0.108 · หมุดสิบเรื่องและแบบอ้างอิงการ์ดสวน

ปักได้ 10 เรื่องรวมต่อบัญชี เลือกขึ้นหน้าแรกได้ 2 เรื่อง ใช้ [ภาพหน้าแรกทุเรียนพูทอง](review/home-orchard-gold-reference.png) เป็นเกณฑ์ด้านภาพของการ์ดสวน และใช้ต้นแบบเลือกหมุดสำหรับตรวจวิธีกด ตาม [Slice 25](slices/25.md#pin-limit)

## Prior decision · revision0.107 · เลือกหมุดขึ้นหน้าแรก

ให้เจ้าของเลือกและเรียงหมุดหน้าแรกได้สองเรื่อง ตรวจ [ตัวอย่างที่กดได้](review/home-pin-picker.html) ก่อนลงส่วนประกอบในแอปจริง ตาม Slice 25

## Prior decision · revision0.106 · ระบบออกแบบจากภาพหน้าแรก

ยึด [ภาพหน้าแรกบนมือถือ](review/home-orchard-gold-reference.png) เป็นภาพอ้างอิง ตกลงระบบออกแบบร่วมก่อนผลิตโลโก้ทุเรียนเนื้อทองและชุดภาพ ตรวจหน้าแสดงตัวอย่างกับภาพขนาดเท่ากันตาม [Slice 25](slices/25.md#home-gold) คุยจุดต่างของหน้าอื่นก่อนลงมือ

## Prior decision · revision0.105 · ภาพเทียบแบรนด์บนมือถือ

ทดลองโลโก้ในหน้าแรกและมาสคอตในหน้าเพิ่มสวนแรก รอเจ้าของเลือกก่อนนำไปใช้จริง ตาม Slice 25

## Prior decision · revision0.104 · มาตรฐานการแสดงผลร่วมกัน

ใช้ฟอนต์ สี ปุ่ม และช่องไฟร่วมกันในสมุด หน้าแนะนำ หลังบ้าน และ Showcase ตรวจหน้าจริงและส่งขึ้น staging ตาม Slice 25

## Prior decision · revision0.103 · ตรวจ Showcase บน staging

ส่งหน้ารวมออกแบบที่ปรับระยะปุ่มและฟอนต์ขึ้น staging ให้เจ้าของเปิดจากโทรศัพท์ก่อน redesign

## Prior decision · revision0.102 · หน้ารวมระบบออกแบบ

นำงานนัดดูสวนไปรวมกับรอบ redesign เริ่มด้วยหน้าตรวจงานออกแบบจากระบบที่ใช้อยู่ ตาม Slice 25

## Prior decision · revision0.101 · ถ่ายจากฟอร์มด้วยกล้องเครื่อง

Lite และ Pro ใช้กล้องเครื่องเมื่อกดถ่ายจากฟอร์ม กล้องช่วยเล็งเปิดจากรูปเดิมผ่าน “ถ่ายตามรูปนี้” เฉพาะ Pro ตาม Slice 25

## Prior decision · revision0.100 · ถ่ายก่อน เทียบในไทม์ไลน์

ถ่ายจากฟอร์มได้ทันที เลือกรูปย้อนหลังในสวนเมื่อจะเทียบ และสลับภาพทึบในแผ่นเดียวตาม Slice 25

## Prior decision · revision0.99 · กล้อง Pro ถ่ายมุมเดิม

ใช้กล้อง Pro ร่วมกันทุกฟอร์มที่แนบรูปได้ และเปิดจากรูปเดิมได้ทันที ตามขอบเขตใน Slice 25

## Prior decision · revision0.98 · ตำแหน่งกลับของสมุด

ให้หน้าที่มีทางกลับใช้ปุ่ม “กลับ” ตรงข้ามโลโก้ในหัวหน้าเดียวกัน คงทางกลับตามบริบทและการยืนยันก่อนออกจากฟอร์ม ตาม Slice 25

## Prior decision · revision0.97 · เปิดรายละเอียดใต้แถวในไทม์ไลน์รุ่น

แตะแถวเพื่อดูบันทึกใต้วันนั้น เปิดได้ทีละแถวภายในหน้าต่างเดิม ตามเกณฑ์ Slice 25

## Prior decision · revision0.96 · อ่านประวัติการตัดของรุ่น

เมื่อเปิดบันทึกของรุ่น ให้เห็นเส้นเวลาจากวันปัดถึงแต่ละมีดทันที พร้อมอายุหลังปัด ระยะห่างจากมีดก่อน และมีดที่เจ้าของยืนยันว่าหมดรุ่น แสดงเฉพาะเรื่องที่เกี่ยวข้องเพิ่มเติมจริง ๆ ตามเกณฑ์ Slice 25

## Prior decision · revision0.95 · จากวันปัดดอกถึงมีดที่ตัดหมดรุ่น

หน้าแรกติดตามรุ่นที่ยังมีผลอยู่บนต้นข้ามปีและข้ามระยะสวน จดปัดดอกครั้งเดียวแล้วผูกแต่ละมีดกับรุ่นนั้น เมื่อเจ้าของยืนยันว่าตัดหมดจึงนำเฉพาะรุ่นนั้นออกจากหน้าแรก ประวัติและการเทียบสองบันทึกยังอยู่ในไทม์ไลน์ พักการเทียบปีอัตโนมัติ ให้ทำเรื่องรุ่นที่ยังตัดอยู่ก่อนงานถัดไป ตามเกณฑ์ใน Slice 25

## Prior decision · revision0.94 · current production only

Pause automatic season comparison. Home shows current-year production in the current garden round. Historical records and manual date/photo comparison stay in the garden timeline.

## Prior decision · revision0.93 · latest season on Home and full-page history

Keep older cohorts in the garden’s historical comparison. Use a full-page table anchored to the latest season, accessible from Home and the timeline heading.

## Prior decision · revision0.92 · prior-season comparison

Deliver the Pro garden timeline comparison with the same-garden, two-season example available to the owner on staging. Follow the milestone and source-record acceptance in slice 25.

## Prior decision · revision0.91 · feedback and Lite gardens

Use transient success feedback, persistent read-only context and a deferrable one-garden selection sheet. Remove garden write commands from read-only views while retaining the server checks.

## Prior decision · revision0.90 · confirm entry intent

Apply consistent save and exit confirmation to the seven journal entry forms and edits. Verify accidental default harvest handling, browser Back, and successful return.

## Prior decision · revision0.89 · contextual actions

Apply the owner-reviewed action placement contract in product DESIGN.md to journal views, linked records and contextual task bars. Verify rendered actions and return paths before staging.

## Prior decision · revision0.88 · shared comparison results

Use one result sheet and photo layout for linked journal photos and timeline records. Preserve the date basis and return to the originating context.

## Prior decision · revision0.87 · app-wide interaction consistency

Audit shared navigation, dismissals, action labels and photo states across the grower app and check public and operator entry points. Use the mobile interaction rules in the product DESIGN.md for future changes.

## Prior decision · revision0.86 · timeline actions

Keep capture and comparison in the garden footer. Provide an explicit return to the source record in linked timelines and cancel within comparison.

## Prior decision · revision0.85 · mobile comparison and keyboard layout

Provide bottom actions and a large photo result sheet on both timelines. Keep the save action at the usable viewport edge when editing. See slice 25.

## Prior decision · revision0.84 · task-specific forms and voluntary linked timelines

Choose a task first. Garden phases belong to the garden timeline and linked records can span them. See slice 25.

## Prior decision · revision0.83 · note-first capture and optional phase summaries

Open a free-form record directly, offer explicit shortcuts for dated work, and show each garden summary from the facts available. See slice 25.

## Prior decision · revision0.82 · simplify garden capture before Pro acceptance

Keep daily records quick, combine symptoms and care, and manage garden phases from the timeline. Verify on the existing staging alias before promotion. See slice 25.

## Prior decision · revision0.81 · staging address and photo visibility

Keep the existing Vercel staging alias. Hide the photo disclosure on unsupported records with no existing photos. See slice 25.

## Prior decision · revision0.80 · persistent two-season staging fixture

Use dedicated synthetic QA membership, fixed dates, multiple photo angles and a single-season comparison garden. Verify repeatability and private media through member APIs. See slice 25.

## Prior decision · revision0.79 · integrate remaining staging and marketing work

Continue independent staging slices while Google OAuth awaits owner verification. See slice 25 for photo overlay, data, camera, season comparison, funnel and Android Ops acceptance.

## Prior decision · revision0.78 · dated photo pairs in the timeline

Implement the Lite photo pair from the 0.73 agreement in the existing interval tool and verify on staging while owner OAuth is pending.

## Prior decision · revision0.77 · active Lite garden on staging

Use Ops to test one writable garden on Lite, multiple gardens on Pro and an explicit choice after downgrade. Preserve access to previous records and photos. See slice 25.

## Prior decision · revision0.76 · deliver Ops Core on staging

Continue member administration on staging while Google Cloud sign-in awaits owner passkey. Verify owner-only access, membership transitions and audit before mobile owner acceptance.

## Prior decision · revision0.75 · persistent staging

Use one persistent isolated Supabase staging project with a stable Vercel Preview URL. Verify organization and available quota before provisioning. See slice 25.

## Prior decision · revision0.74 · preview and owner operations first

Prepare an isolated mobile preview and owner-only member operations before Lite/Pro feature testing. Reuse Ops for marketing measurement. See slice 25.

## Prior decision · revision0.73 · compare photos from timeline records

Lite shows a photo pair directly in the existing interval result. Pro adds same-angle guided capture and an opacity overlay, alongside prior-season lookup from structured milestones. See slice 25 for the capture flow, fallback behavior and mobile acceptance.

## Prior decision · revision0.72 · prior-season garden milestones

Prioritize a read-only same-garden seasonal comparison for Pro over cross-cohort photos. Reuse recorded milestones and existing cycle links. Where season boundaries are ambiguous, offer date-range lookup at review time. See slice 25.

## Prior decision · revision0.71 · timeline photo comparison

Lite includes 20 stored garden tracking images per account and one bottle photo per product outside that allowance. Extend the existing two-record interval selection with an optional photo viewer. See slice 25 and review/timeline-photos.

## Prior decision · revision0.70 · photo comparison UI review

Review mobile visual comparison before implementation. Lite covers product identification and same-story tracking. Pro adds comparison across cohorts, seasons and gardens. Photo quotas remain under review.

## Prior decision · revision0.69 · one active garden on Lite

Lite includes work, trees, phases and flower cohorts in one active garden. Offer Pro before entry for a second garden. Returning Lite users choose the garden to continue and retain read access to other histories and photos.

## Prior decision · revision0.68 · spray comparison allowance

Owner confirms one completed Lite comparison. Keep prior records readable. See slice25 for the upgrade trigger.

## Prior decision · revision0.67 · launch preparation

Review Lite/Pro boundaries with the owner one decision at a time, then sharing, measurement and payment readiness before promoting the app. See slices/25.md.

## Prior decision · revision0.66 · payment methods

Review one-month card and TrueMoney App Redirection alongside default PromptPay for the same 49/99 offers. Merchant capability governs live visibility. See slice24.

## Prior decision · revision0.65 · pricing and PromptPay review

Owner confirms99THB/month and first20 co-development accounts49THB/month for12months after90-day trial. Authorizes application-wide research, Omise PromptPay/account/tracking plan and clickable flow/UI review before implementation. Use existing Google identity and journal; QR-first manual monthly renewal. No live payment, product billing code, analytics collection, merchant submission or deployment authorized at this checkpoint. Commercial policy gaps and merchant eligibility are recorded in slices/24.md.

## Prior decision · revision0.64 · focused farmer feature stories

Owner corrects the prior interpretation: retain orchard art and remove only its visible AI caption. Replace full-app frames with designed feature-scoped scenarios: seven previous spray items and interactive current group comparison, three Home-to-timeline garden states (unassigned, stress, three pollination cohorts), and pin/appointment/original-record return. Use concrete farmer speech and communicate usefulness across the year. Keep full sample as an optional link. Refine the live landing against the supplied visual reference; no production journal or reminder changes.

## Prior decision · revision0.63 · actual app samples

Owner authorizes replacing the simplified landing demos with actual app screens using isolated fictional data and removing the AI orchard illustration. Reuse journal components, expose real detail/timeline/form interactions without authentication or backend writes, and provide bounded mobile viewports with full-screen entry. Preserve existing real journals and notification delivery.

## Prior decision · revision0.62 · implement reviewed landing

Owner approves the visual direction and authorizes implementation after reference research and asset preparation. Build the public responsive landing, isolated three-scenario demo and installation guidance; preserve direct journal access and verify real rendered UI and motion. Prepare a reviewable release under the existing product delivery workflow. No billing, analytics collection, private-data publication or reminder backend changes. Generated orchard illustration is explicitly labeled, pending owner-approved real photography.

## Prior decision · revision0.61 · landing scenarios design review

Owner authorizes updating this workstream and presenting a new desktop/mobile UI proposal before implementation. Slice23 defines a public landing experience around ไม่ลืมอดีต รู้ปัจจุบัน ทันอนาคต: scroll to discover a scenario, tap to reveal its answer, then optionally explore the sample journal. Guidance stays inside the demo; installation and record-linked reminders support the future scenario. This decision authorizes planning and visual review only, not product code, billing, analytics installation or deployment.

## Prior decision · revision0.60 · bottom-sheet browsing

Owner authorizes implementation and deployment: calendar day selection opens a bottom sheet instead of inline rows. Pin collections and original-record details use the same bounded bottom-sheet grammar; preserve list-to-detail return, page position, long-title readability, keyboard dismissal and reduced motion. Audit related dialogs; keep long editing forms as dedicated task surfaces. No journal or reminder data changes.

## Prior decision · revision0.59 · compact date row

Owner corrects date-view spacing: place the calendar button opposite the date on the same row, and remove the separate next-appointment cue entirely. Retain calendar markers, inline day details and pin appointment clocks. Implement and deploy this narrow presentation correction.

## Prior decision · revision0.58 · inline calendar details

Owner approves replacing the date row with calendar view rather than expanding below it. Calendar selection stays on Home, showing bounded scrollable day rows with two-line titles and distinct work/reminder semantics. Row tap opens original record detail; appointment detail leads with appointment controls. Close restores selected date and list scroll; timeline remains an explicit detail action. Remove the day-scoped History extension added in0.57. Implement and deliver through the existing UI deployment flow.

## Prior decision · revision0.57 · Home calendar and identity

Owner requests Home refinement: toggle a compact calendar from the date, distinguish recorded work from active appointments, open a selected day as History list without calendar, collapse pins, show appointment clocks on pinned records, and replace the header mark with the existing Praneet owner-face identity. Remove the separate Home appointment list, retain a compact next-appointment cue so collapsed calendar does not hide due work. Preserve garden feed, record identities and notification delivery. Implement and verify as Slice22 refinement under the continuing UI delivery authorization.

## Prior decision · revision0.56 · mobile spray comparison

Owner approves the rendered HTML proposal and authorizes implementation, verification and deployment as a Slice22 refinement. Replace the narrow two-column comparison with full-width previous/current medicine-and-group rows. Replace native previous-record select with searchable newest-first history, showing date, own title and medicine preview. Preserve draft values, original snapshots, quantity form and explicit copy confirmation. See slices/22.md for acceptance.

## Prior decision · revision0.55 · PWA and reminders next

Owner makes installable PWA and notifications the next product priority. Activate Slice4 around the current garden timeline and original record IDs, replacing the earlier tracking-box interpretation. Preserve online-only capture; installing the app must not reactivate local drafts/outboxes. Deliver installation/device readiness, durable record-linked appointments and server-sent push as independently verifiable checkpoints in slices/4.md. Physical Android delivery with the app closed is required proof, not inferred from browser or sender success. Prior public-trial fresh-account acceptance, retained legacy pending rows and HQ integration remain open independently.

## Prior decision · revision0.54 · public Google trial, core only

Owner authorizes opening to all verified Google accounts rather than an email allowlist. Each gets a private empty journal; never seed examples into a real account. Audit new-account provisioning, journal ownership, RPC isolation and private photo read/write across accounts. Keep existing data and removed-photo recovery intact.

Pause local drafts/offline queues and old pre-timeline Settings tools. Save online with explicit failure/retry, no new durable pending work, no automatic replay or deletion of old pending data. Preserve old pending data with a scoped notice if present. Simplify Settings to account/gardens/shelf/removed work/demo/sign-out, matching accepted Home. Refresh the sample journal around current phase timelines, pins, four garden stages and safe ephemeral edits. Update DESIGN, relevant tests, deploy dev and verify rendered paths. Distinguish synthetic database proof from a real fresh Google/Android sign-in; carry that final owner smoke test explicitly if unavailable.

## Prior decision · revision0.53 · bulk phase assignment

Owner authorizes multi-select unassigned garden work, move into an existing same-garden phase with date-range warning and explicit confirmation, and undo. Preserve dates/details/current phase. Follow DESIGN.md bulk assignment contract; test atomic validation, undo and UI, then deploy dev.

## Prior decision · revision0.52 · retire tag UI

Owner removes the tag feature as unnecessary complexity. Remove capture fields, detail badges, preview fallback and History filter; ignore restored legacy tag filters. Retain stored tags on old records without migration and preserve other search/filter/timeline/pin behavior. Update DESIGN, test and deploy existing dev.

## Prior decision · revision0.51 · capture menu

Owner authorizes redesign and dev deployment of the record chooser shown in the screenshot. Replace nested bordered tiles with flat grouped rows, two understandable headings, restrained colored Lucide icons and compact search/view controls matching accepted Home. Preserve detailed forms, contextual return, search and layout preference. No database changes. Verify normal menu, search to observation, ordinary work form and mobile width.

## Prior decision · revision0.50 · adopt reviewed History

Owner approves the real-code History preview as the normal History screen, with existing dev deployment. Adopt its compact calendar, garden-grouped day results, shared details, full-width search, list/calendar switch and quiet filters. Preserve selected day, filters, return position, saved view preference and accepted Home. The earlier preview URL remains a deep link. No new date-range feature, database change or expanded scope.

## Prior decision · revision0.49 · interval visual polish

Owner requests removal of the phase-start dashed line, comfortable selected-node padding and a more integrated interval result surface. Refine within Slice22: padded rounded selection, compact white sticky result with expandable selected dates/titles. Preserve arithmetic, original data, accepted Home and single bottom Done/Record. Test rendered mobile and deploy existing dev.

## Prior decision · revision0.48 · timeline interval tool

Owner requests a tool to measure days between two recorded events, removal of duplicate inline record actions, and an understandable phase-start marker. Implement within Slice22 and deploy dev. See SUNRISE-UI.md interval contract. Preserve the accepted Home, existing records and timeline return/filter behavior. No database writes or new schema are needed.

## Prior decision · revision0.47 · sunrise reference and four garden scenarios

Owner authorizes implementation/deployment matching the selected green/orange Home and vertical timeline reference, including typography, geometry and restrained motion, not a palette-only change. See [SUNRISE-UI.md](SUNRISE-UI.md). Add four modest, natural-language garden scenarios to the existing owner dev journal, without visible simulation labels; retain separate manifest/IDs for later cleanup and preserve all original records. These are staged records for owner evaluation, not factual field observations or agronomic recommendations. No deletion or auth change.

## Prior decision · revision0.46 · reference-matched Home

Owner authorizes the selected header, search, date, portrait pins and compact bold feed presentation. Apply FEED-CARDS.md revision0.46, update DESIGN.md, verify rendered mobile and deploy existing dev. Domain/data behavior is unchanged.

## Prior decision · revision0.45 · implement approved garden feed

Owner selects the0.44 one-garden card proposal and authorizes implementation, tests and existing dev deployment. Apply FEED-CARDS.md with the approved compact actions and phase-specific rows, preserve original-record routes and return state. Add optional pollination marker metadata without changing identity or migrating/deleting old records. Use existing garden ordering and progressive display; favorites and smart ranking are not part of this change. Physical Android acceptance remains separate.

## Prior decision · revision0.44 · one garden per feed card, design review first

Owner requests workstream update and a visual feed-card proposal before app changes. [FEED-CARDS.md](FEED-CARDS.md) defines the current Home refinement: information first, one card per garden, latest spray/fertilizer/water plus relevant recorded phase details within that card; multiple pollination cohorts stay inside their garden. One compact contextual record action, access to the full all-phase timeline, no oversized top composer. This supersedes conflicting Home/card presentation in earlier designs, not stored-record semantics. Current scope is documentation and mockup only. Do not implement or deploy this refinement until owner review. Prior19–22 delivery remains recorded in closeouts, with physical-device acceptance unresolved.

## Prior decision · revision0.43 · implement the accepted vertical prototype

Owner approves sequential implementation and existing dev deployment of slices19–22, beginning with19. Ship a testable checkpoint for each slice and continue without waiting for overnight mobile feedback; stop the affected work if an unresolved owner decision is required. This supersedes the prior per-slice permission gate. Prototype acceptance is not physical-device validation. Real notifications, OCR, billing and export remain outside this authorization.

Use the accepted vertical timeline with restrained motion, detailed spray and previous/current comparison. New photos are offered only for observation/development/symptom evidence, not on every ordinary task; preserve access to existing photos. Every new upload and thumbnail must be encoded as WebP, strip source metadata, constrain dimensions and compress while preserving useful visual detail. Existing JPEG objects remain readable/recoverable. Storage MIME/path validation must be compatible before deploying the encoder; do not silently upload a fallback PNG/JPEG. Failed conversion retains the draft for retry.

## Prior decision · revision0.42 · vertical timeline with restrained motion

Owner rejects the node/graph prototype and chooses the previous vertical phase/inner-work timeline, with motion to ease expansion, collapse and return. Remove graph camera, pan, pinch, zoom controls and graph dependencies from planned scope. TIMELINE-FIRST.md is current timeline authority. Detailed spray, shelf and previous/current comparison from GRAPH-SPRAY.md remain in scope; that document's graph design is superseded. Home and pin/reminder direction unchanged. This updates the design/plan only; production implementation and deployment remain awaiting go-ahead.

## Prior decision · revision0.41 · graph timeline and detailed spray review

Owner accepts Home and pin/reminder design direction and requests an interactive expandable/zoomable graph timeline plus detailed spray/shelf/previous-current comparison, with performance research before real changes. [GRAPH-SPRAY.md](GRAPH-SPRAY.md) is the graph/composer/performance contract; TIMELINE-FIRST.md remains domain/navigation authority. Production performance/device acceptance is not established by this prototype. This checkpoint authorizes documentation and isolated prototype only, no app deployment or data changes.

## Prior decision · revision0.40 · timeline-first design review

Owner approves consolidation of garden timeline as the core, explicit garden phase changes, ordinary recording without tracking setup, and pins/reminders as references to original timeline nodes. See [TIMELINE-FIRST.md](TIMELINE-FIRST.md) for the authoritative current contract, five broad phase names, flow/edge cases, and T01–T14 acceptance. It supersedes conflicting current/older box, crop-navigation, followed-subject and context-first requirements below. [VERTICAL-DELIVERY.md](VERTICAL-DELIVERY.md) defines revised end-to-end slices.

Owner explicitly permits removing/replacing unused UI and code rather than preserving legacy architecture. Current authorization is **documentation plus isolated UI review only**, not application implementation, database deletion/migration, real reminders or deployment. Do not start19 until review and implementation go-ahead. Prior18 mobile acceptance remains a closeout item, not fabricated from the design decision.

## Prior decision · revision0.39 · incremental vertical delivery

Owner authorizes implementation in owner-reviewed vertical slices, preserving a whole-app direction. Begin Slice18 now, including tests and existing dev deployment so the owner can try it. No automatic progression: each delivery remains awaiting owner mobile acceptance and corrections before the next slice. See VERTICAL-DELIVERY.md for the whole-app map and acceptance gates. CONTEXT-FEED.md and DESIGN.md remain the visual/semantic direction, augmented by text-first expandable phase chapters, filters and explicit confirmation for unusual same-subject phase changes. Do not implement an all-app refactor as one release.

## Prior decision · revision0.38

Owner requests consolidation of context-first capture, own grower wording, seamless leaf-to-harvest continuity without mandatory crop creation, and Facebook-inspired Home/Composer/Timeline UI examples. See [CONTEXT-FEED.md](CONTEXT-FEED.md) for the complete contract, flows, visual proposal and K01–K12 acceptance. This supersedes conflicting0.37 interpretations: context comes from explicit action selection and the entry point, not keyword inference. Human titles remain editable while stable event meaning and subject identity organize history. Pollination is a chosen counting anchor within the same subject, not proof of fruit set. Partial harvest does not close a subject; new leaves do not silently close concurrent fruit or disease. Existing round/cohort data remains accessible; no inferred crop reset is required.

**Documentation and UI concept only. No implementation, data migration or deployment in this checkpoint.** White-card/neutral-feed visual language with Durianote green is a review proposal, not current deployed appearance. Generated examples are not rendered-layout or Android evidence. Slice16/16U and future work remain open.

## Prior decision · revision 0.37

Owner confirms syncup and authorizes detailed research, consolidated DESIGN.md/workstream updates and isolated interactive UI examples (Home → capture → recognizable prior observation → connection preview → timeline plus component/state examples). **Documentation and prototype only; no application implementation, schema/data changes, deployment or external-access change authorized in this checkpoint.** See [CONNECTED-JOURNAL.md](CONNECTED-JOURNAL.md) for full scope, sources, acceptance and prototype boundaries. It supersedes conflicting UI/flow/priority statements in earlier revisions; past slice delivery evidence remains valid history, not acceptance of the new design.

First-value data derives from all actual plot records, independent of tracked boxes. Human event titles dominate timeline; stored task category is secondary. Ordinary capture offers contextual recognizable candidates only when useful, explicit selection + preview, new/unsure exits, no automatic causal/group/cohort inference. Preserve old records and rich domain relations while hiding large cycle/cohort/season management from primary v1 flows. Reminder and label scanning remain separately staged; pricing/yield claims unproven. Recipe-required validation change is a proposed implementation requirement to explicitly test, not silently applied here.

## Project links

| Project ID | Role | Local binding |
|---|---|---|
| `praneet-durianote` | แอปแยก เก็บข้อมูลของตัวเอง | checkouts/praneet-durianote |
| `ciel-os` | แผนและหลักฐาน | . |

## Two-layer round timeline · revision 0.35

Owner authorizes implementation/tests/dev deployment of the two-layer round timeline, phase-recording buttons and title/subtitle pattern, together with prior browser comments. Supersedes0.34 job-preview proposal: remove duplicated round work list; keep only “ค้นงานในรอบนี้” opening exact round-scoped History list. Outer nodes show actual subject/milestone starts and age; inner timeline expands linked works with shared details. Leaf sets and simultaneous disease/cohorts remain independent, unknown dates truthful, archived history retained. “ตอนนี้สวนถึงไหนแล้ว” shows recorded active subjects, not an inferred stage from latest work. Phase buttons describe observation/action and why to record; flower/fruit continuation selects existing cohort. No new schema or automated agronomy decisions.

## Round timeline and control refinement · revision 0.34

Owner requests a proposal and workstream update for seven browser comments, not implementation/deployment in this turn. Use UI-REVIEW.md revision0.34 proposal: unified outlined Back, compact left-aligned management actions, no inner focus frame in Home search, collapsible vertical round timeline, and a short searchable/filterable job preview linking to History with exact round scope. Keep accessibility focus indication on the composite search control for keyboard users. Existing 16U acceptance remains open.

## แถบงานและทางกลับ · revision 0.33

เจ้าของอนุมัติทำและ deploy แถบหน้าย่อย กลับต้นทาง และหน้าแผงจดงานทั้งแอป. เมนูหลักสี่ช่องคงที่; หน้าย่อยใช้ toolbar กลับ/งานหลัก/จัดการ ไม่สลับความหมายแท็บหลัก. จดงานทั่วไปเป็นหน้าเลือกงานค้นได้และเลือกไอคอน/รายการแล้วจำค่า จากนั้นเข้าฟอร์มเดียว. จดจากแปลง/รอบ/เรื่องรักษาบริบทและบันทึกคืนต้นทาง; แก้งานคืนรายละเอียดเดิม. Header แสดงปลายทางกลับ ปุ่มกลับล่างและ browser Back สอดคล้อง คืนวัน/คำค้น/ตัวกรอง/ตำแหน่ง. Modal ยังคงใช้รายละเอียดร่วม ตัวเลือกสั้นและยืนยัน. ไม่มี schema/auth/retention change; 16U ยังต้องรับบน Android.

## ปรับหลังลอง Android · revision 0.32

สวนของฉันใช้ timeline ของรอบแยกตามแปลง ลดกรอบซ้อนและย้ายปุ่มเพิ่มรอบ/จดงานเข้าแปลง. รอบที่ไม่ระบุวันต้องเห็นได้โดยไม่ถูกเรียกรอบก่อนหน้า; รอบมีวันเรียงล่าสุดก่อน รอบเก่าพับค้นได้. แก้หน้าจดเลื่อนถึงท้ายและให้เนื้อหาสุดท้ายพ้นปุ่มบันทึกทั้งตอนย่อขยายส่วนเสริมและตัวอักษรใหญ่. อยู่ใน 16U ซึ่งยังรอ acceptance ไม่ใช่ปิดทั้ง slice16.

## ยกระดับคุณภาพ UI · revision 0.31

เจ้าของขอให้ของจริงมีคุณภาพการออกแบบเทียบภาพต้นแบบ ไม่หยุดที่ functional UI. 16U เป็นงานยกระดับ design system และนำไปใช้ครบทุกหน้า ตาม UI-REVIEW.md และ product DESIGN.md. เพิ่ม visual acceptance V01–V06 และหลักฐานภาพจาก browser จริงก่อนส่ง; คำสั่งนี้อนุมัติอัปเดตแผน/มาตรฐาน ยังไม่เริ่มแก้แอปหรือ deploy.

## Flow เพิ่มเติม · revision 0.30

เจ้าของยืนยันหน้าจดเดียวเลือกชนิดงานได้ ปุ่มเฉพาะงานเป็น preset ของฟอร์มเดียว ไม่มี batch หลายงานต่อการบันทึกหนึ่งครั้ง. หน้าแรกตอบเรื่องที่ตาม ค้นงานได้; สวนของฉันแยกแปลงแสดงรอบล่าสุดและพับรอบก่อน. นโยบายติดตามและฐานวิจัยสำหรับ review อยู่ที่ [FLOW-RESEARCH.md](FLOW-RESEARCH.md) ใช้ประกอบ 16U; ยังไม่อนุมัติเริ่ม refactor/deploy ในคำสั่งนี้. ปิดทั้งรอบยังเป็น17 และเตือนเป็น4.

## ข้อตกลงของผลิตภัณฑ์

- หน้าแรกค้นคำไทยจากชื่อแปลง ต้น งาน รายการที่ใช้ แท็ก และโน้ต แนะนำคำใกล้เคียงพร้อมวันที่และแปลง กดถึงบันทึกต้นทาง แยกผลที่ตรงจริงจากคำที่แนะนำ
- สร้างชื่อแปลงในฟอร์ม มีหน้าแก้ชื่อภายหลัง ชื่อโซนใช้เป็นชื่อแปลงได้ ต้นอยู่ในแปลงเดียว เพิ่มจากฟอร์มเมื่อจำเป็น ชื่อซ้ำข้ามแปลงได้ มี Timeline รายต้นและปิดการติดตามได้โดยเก็บประวัติ
- Timeline ตั้งต้นทุกแปลง จัดกลุ่มแยกแปลง ค้นและเลือกแปลงได้ แบ่งวัน ล่าสุดก่อน แถวเดียวเห็นประเภท รายการหลัก แท็ก และต้นถ้ามี แตะอ่านรายละเอียด ใช้ตัวกรองแยกประเภท/แท็ก ทำใบ ทำดอก ดูแลลูก เป็นคำเริ่มต้นและเพิ่มได้เอง ไม่บังคับเปิดรอบผลิตก่อนจด แต่เลือกจัดเข้ารอบและปิดรอบภายหลังได้
- เรื่องติดตามอิสระอยู่ในแปลงเดียว ตั้งชื่อแล้วเริ่มจดได้ ดูวันที่ งาน และเวลาที่ผ่านไป แตะงานในกล่องเพื่อเปิดรายละเอียดใน modal เรื่องเป็นรายการที่ผู้ใช้เลือกเอง แยกวันเริ่มสำคัญออกจากวันที่ทำล่าสุด นับวันปฏิทินไทย งานเก่าที่เพิ่งกรอกไม่รีเซ็ตวัน หนึ่งกล่องมีหลายงาน หนึ่งงานอยู่ได้หลายกล่อง ในกล่องแสดงระยะห่างของงานและเปิดบันทึกต้นทางได้
- พ่นยา ใส่ปุ๋ย ให้น้ำ เป็นสามประเภทหลัก เพิ่มงานทั่วไป สิ่งที่พบ พัฒนาการ และวิธีรักษาตามสิ่งที่ทำจริง โน้ตและภาพเป็นตัวเลือก เมื่อคิดต่อถังให้ระบุขนาดถังและปริมาณต่อถังของแต่ละรายการ จำนวนถังและหมายเหตุเป็นตัวเลือก คัดลอกรายการเดิมได้ รายการจำนวนมากค้นและเพิ่มใน modal ไม่เรียง pill ยาว
- เตือนตามข้อความและเวลาที่ผู้ใช้เลือก ผูกกับบันทึก เลื่อน ยกเลิก เปิดจากการเตือน และดูที่ถึงกำหนดในแอปได้
- รายการสารตั้งต้นให้ค้นตามชื่อสามัญไทย/อังกฤษ ชื่อการค้าเสริม รายการตั้งต้นเก็บกลุ่มตามสารออกฤทธิ์และแหล่งอ้างอิง ส่วนฟอร์มยาให้กรอกชื่อกลุ่มในช่องข้อความเดียว สารผสมมีหลายรายการ สถานะชั้นของแต่ละสวนเริ่ม “ยังไม่ระบุ” จนกด มี/หมด การจดย้อนหลังไม่เปลี่ยนสถานะชั้น
- ปุ๋ยมีฟอร์มและรายการแยกจากยา บันทึกสูตร วิธีใส่ ปริมาณ หน่วย ฐานต่อถัง/ต่อต้น/รวม ดูวิธีใส่จาก workstreams/praneet-orchard-001/slices/12.md
- ระบบคนงานและค่าแรงอยู่นอกขอบเขต รอบผลิตแบบเบาอยู่ในขอบเขตใหม่ การขายผ่าน Reel → เดโม → เข้าด้วย Google → ตรวจสิทธิ์ → ชำระเมื่อจำเป็น → เปิดสมุดและคู่มือ เป็นการทดลองหลังพิสูจน์การใช้งาน ข้อเสนอราคาและอายุสิทธิ์ยังเป็นสมมติฐาน

## ทิศทางเฉพาะสวนทุเรียนที่เจ้าของเลือก

- หนึ่งเรื่องอยู่ในหนึ่งแปลง งานมีขอบเขตที่ทำจริงแยกจากเรื่องที่เชื่อมไว้ หนึ่งบันทึกเชื่อมหลายเรื่องได้โดยไม่ทำสำเนาหรือนับปริมาณซ้ำ
- รอบผลิตตั้งชื่อและวันเริ่มได้ ข้ามปีและซ้อนช่วงเวลาได้ ไม่บังคับทั้งแปลงอยู่ระยะเดียว การเปลี่ยนวันรอบไม่ย้ายบันทึกเงียบ ๆ
- ทำใบเป็นภาพรวมต่อเนื่อง มีชุดใบไม่จำกัดจำนวน แต่ละชุดมีวันเริ่ม ภาพ พัฒนาการและงานของตัวเอง เริ่มชุดใหม่ไม่ปิดชุดเก่าเอง เปลี่ยนชื่อเป็นเพียงประวัติชื่อ
- เตรียมออกดอกเก็บฝน ความชื้นดินและงานทั่วไปแบบเลือกจด เมื่อพบตาดอกเริ่มรุ่นจากบันทึกนั้นได้ รุ่นดอกต่อเนื่องเป็นรุ่นผลเดิม หลายรุ่นอยู่พร้อมกันได้ ไม่เลื่อนพัฒนาการตามอายุอัตโนมัติ
- โรคและแมลงเริ่มจากพบอาการได้โดยไม่ทราบชื่อหรือยังไม่รักษา ผูกต้น/ขอบเขตจริง เก็บสิ่งที่พบ สิ่งที่ทำ และสิ่งที่เปลี่ยน ข้ามรอบผลิตได้ การเกิดซ้ำหลังจบเป็นครั้งใหม่ที่เชื่อมประวัติเดิม
- วันดอกบานและวันปัดดอกเป็นคนละเหตุการณ์ ผู้ใช้เลือกฐานนับและเป้าหมายวันเอง แสดงครบเป้าหมาย/วันคาดตามค่าที่ตั้ง ไม่รับรองพร้อมตัด หลายวันแสดงช่วงหรือแยกรุ่น ไม่เฉลี่ยเงียบ ๆ รองรับตัดหลายครั้งในรุ่นเดิม จดวันที่ตัดและน้ำหนักประมาณกิโลกรัมเมื่อทราบ ไม่ต้องนับลูก ตัดหมดรุ่นไม่ปิดรอบสวน
- รูปเป็นตัวเลือก มีวันสังเกต/ถ่ายแยกจากวันอัปโหลด ดูภาพแรก ล่าสุด และเทียบสองวันได้ ร่างข้อความต้องไม่หายเมื่อถ่ายรูปหรือส่งรูปไม่สำเร็จ
- หน้าแรกแสดงเรื่องที่ปักไว้ อายุหมุดหลักและงานล่าสุดแยกกัน จดจากเรื่องเติมบริบทให้ จดทั่วไปไม่ต้องเลือกเรื่อง รายละเอียด/modal และการคืนวัน/ตัวกรอง/ตำแหน่งเดิมใช้ร่วมกัน
- ปิดรอบเก็บประวัติ ไม่ลบงานหรือรูป ไม่ปิดโรคและรุ่นค้างอัตโนมัติ แสดงสิ่งค้างก่อนยืนยันและเปิดรอบกลับได้
- สารผสมเก็บสารออกฤทธิ์/กลุ่มที่ทราบตามวันที่ใช้ แยก FRAC/IRAC ในความหมาย ไม่เดาข้อมูลที่ขาด แสดงประวัติกลุ่มซ้ำได้ แต่ไม่วินิจฉัยดื้อยาหรือแนะนำการสลับสารจากเลขกลุ่มลำพัง
- เรื่องอิสระเดิมใช้ต่อได้ ไม่แปลงชื่อเก่าเป็นชุดใบ/รุ่นโดยเดา การขายภาพและการเทียบประวัติเป็นสมมติฐาน ยังไม่ตกลงราคา และไม่ใช้การปิดกั้นอ่านข้อมูลเดิมเป็นข้อสรุปด้านรายได้

## ขอบเขตและแผนลงมือ

เจ้าของอนุมัติให้อัปเดตทิศทาง ต้นแบบ และแผน implement/refactor ให้ครบก่อนเริ่ม ใช้ slice 13 เป็นจุดตรวจรับการออกแบบและแผน การลงมือ slices 14–17 การเปลี่ยนฐานข้อมูล และการ deploy ต้องมีคำสั่งเริ่มงานถัดไป แบบหน้าจอและ flow ฉบับ 0.24 ได้รับการรับรองให้บันทึกเป็นข้อกำหนดแล้ว คำสั่งรอบนี้ครอบคลุมแผนและ DESIGN.md ไม่ใช่เริ่มแก้โค้ด ฐานข้อมูล หรือ deploy Slice 4 การเตือนรอให้ความหมายเรื่องติดตามนิ่งก่อน

ดู [UI และ flow ที่รับรอง](UI-FLOW.md) คู่กับ product DESIGN.md ฉบับ 0.24 ส่วน [ต้นแบบทดลองกดเดิม](prototype.html) เป็นภาพทดลองรุ่นก่อน ไม่ใช่ข้อกำหนดหน้าตาล่าสุด และไม่เชื่อมบัญชีหรือฐานข้อมูลจริง

[แผน implement และ refactor](IMPLEMENTATION.md) เป็นข้อกำหนดร่วมเรื่องสถาปัตยกรรม ข้อมูล การซิงก์ ภาพ การย้าย/กู้คืน การทดสอบ และการส่งขึ้นเว็บ ส่วนขอบเขตและเกณฑ์รับแต่ละช่วงอยู่ใน slice ของตนเอง ไม่ใช้แผนเก็บสถานะความคืบหน้า

ลำดับส่งมอบ: 14A แยกแกนโค้ด → 14B ข้อมูลรายรายการ → 14C ร่าง/ออฟไลน์/ภาพ → 14D ชุดใบและรอบแบบเบา → 15 โรคและแมลง + 15U หน้าจอร่วมตามแบบที่รับ → 16A เตรียมดอก/รุ่น/วันนับ → 16B ผลและเก็บเกี่ยว → 16U ปรับ UI ร่วมทั้งระบบ → 17 ปิดรอบ/ประวัติ/ส่งออกพื้นฐาน ตัวอักษรเป็น checkpoint ภายใน slice เดิม ไม่ใช่ slice ใหม่ แต่ละ checkpoint ต้องมีผลที่เปิดลองได้ เกณฑ์ตรวจ และ closeout ก่อนเดินต่อ

คง Vite + JavaScript, Google login, Vercel และ Supabase แยกโมดูลตามหน้าที่โดยไม่ย้าย framework ทั้งแอป รูปใช้ Storage ส่วนตัว ไม่เพิ่มระบบทีม AI วินิจฉัย เซนเซอร์ หรือการขายสมาชิกในรอบนี้

## เว็บไซต์ ข้อมูล และการขาย

- ใช้เว็บ dev จริงบน Vercel Pro ที่ `durianote.ptplant.com` เป็นที่ลองงานหลักบนมือถือ เก็บโค้ดใน Git และตรวจโค้ดก่อนส่งขึ้น
- เข้าใช้ด้วย Google ผ่าน Supabase Auth ปุ่มเดียว ช่วงพัฒนาให้เฉพาะบัญชีเจ้าของเปิดสมุด ตรวจสิทธิ์ที่ข้อมูลรายสวนและรูปส่วนตัวด้วย เมื่อเปิดทดลองขายจึงเปิดเดโมสาธารณะและผูกยอดชำระกับบัญชี
- ใช้ Supabase Postgres เก็บข้อมูลสมุด, Auth สำหรับบัญชีและสิทธิ์รายสวน และ Storage แบบส่วนตัวสำหรับภาพติดตาม ให้รูปผูกกับบันทึกและใช้สิทธิ์ของสวนเดียวกัน
- ทำร่างและงานค้างส่งแยกตามบัญชีใน slice 14C แสดงสถานะอยู่ในเครื่อง/ส่งแล้ว/รูปค้างให้ต่างกัน ส่งซ้ำไม่สร้างงานซ้ำ และจัดการข้อมูลชนระดับรายการตาม IMPLEMENTATION.md; ไม่ถือว่าการเก็บเฉพาะเครื่องเป็นข้อมูลสำรองถาวร
- Stripe Payment Links + PromptPay เป็นตัวเลือกแรกสำหรับทดลองขาย ราคา อายุสิทธิ์ และขั้นตอนผูกยอดชำระกับบัญชีผู้ซื้อยังต้องตกลง

## หน้าจอและการโต้ตอบ

ใช้แบบ 3 “สวนยามเช้า” โลโก้พระอาทิตย์เหนือแนวสวน พื้นครีม ตัวอักษรเขียวเข้มและสีเขียวอ่อนสำหรับตัวเลือก อ้างอิง DESIGN.md ในโครงการ praneet-durianote อ่านบนมือถือกลางแจ้งเป็นเป้าหมายที่ต้องลองบนเครื่องจริง
เมนูหลักคง วันนี้ / ประวัติ / จดงาน รายละเอียดบันทึกใช้ modal ร่วมทุกที่ หน้าเรื่องแยกการทำใบ โรค รุ่นดอก–ผล และเรื่องอิสระ ภาพรวมรอบสวนเข้าจากหน้าแรกและแปลง โดยไม่เพิ่มเมนูล่างตามทุกประเภท คงประวัติแปลง/รายต้น ชั้นยาและปุ๋ย และจัดการสมุดไว้ การเตือนและหน้าขาย/ชำระเงินยังรอแผนที่เกี่ยวข้อง

ใช้ modal พร้อมพื้นหลังหรี่สำหรับงานย่อยที่ต้องกรอกหรือยืนยันแล้วกลับที่เดิม เช่น เพิ่มยา/ปุ๋ย แก้โน้ตของสวน เพิ่มแปลง ต้น หรือกล่อง เลือกงานเก่าเข้ากล่อง เปลี่ยนชื่อ เริ่มชุดใบใหม่หรือรุ่นใหม่เป็นคนละคำสั่ง ตั้งหรือเลื่อนเตือน และยืนยันการลบ บันทึกแล้วคืนตำแหน่งเดิม ยกเลิกแล้วทิ้งเฉพาะค่าที่ยังกรอกใน modal และคงร่างงานด้านหลัง การค้น กรอง และแตะสถานะมี/หมดทำที่รายการโดยตรง ส่วนฟอร์มจดงานหลักมีหน้าของตัวเอง

หน้าเข้าสมุดใช้ปุ่ม “เข้าสู่ระบบด้วย Google” เพียงปุ่มเดียว ใช้สถานะรอชุดเดียวกันทั่วทั้งแอป หน้าเปิดครั้งแรกแสดง skeleton ตามโครงข้อมูลจริง คงหัวหน้าและพื้นที่เนื้อหาไว้ เมื่อมีข้อมูลเดิมระหว่างรีเฟรชให้อ่านต่อได้ ปุ่มที่กำลังส่งแสดงการหมุนพร้อมคำกริยาและกันการกดซ้ำ รวมถึงใน modal โหลดพลาดให้ลองใหม่เฉพาะส่วนโดยรักษาร่างและตัวกรอง แยกสถานะไม่มีข้อมูล ออฟไลน์ และรอซิงก์ออกจากสถานะกำลังโหลด ใช้สี ระยะ และจังหวะเดียวกันและรองรับการลดการเคลื่อนไหว

## หน้าจอที่รับรองใน revision 0.24

- หน้าแรกเน้นจดและเรื่องที่ตาม: ชื่อจาก Google พร้อมวันที่ พ.ศ., avatar/ตั้งค่าเป็นทางเข้าเดียว, เมนู 3 × 2 แตกใบอ่อน/พ่นยา/ใส่ปุ๋ย/เจอโรค/ให้น้ำ/จดบันทึก, ค้นบันทึกเก่าไปประวัติ, ทางเข้ารอบสวน และรายการติดตาม ไม่มีจดล่าสุดหรือแถบร่างทั่วไป
- รายการติดตามตั้งต้นเป็น list cards ปักไว้ก่อน เลือกสองคอลัมน์ได้; modal จัดมุมมองรวมค้นแปลง ประเภท การจัดกลุ่มและเรียง จำมุมมอง/ตำแหน่ง แสดงจำนวนและดูเพิ่ม ไม่ใช้ auto-slide หรือ infinite scroll เป็นค่าเริ่มต้น
- ใช้คำบนหน้าจอ “รอบสวน” แทนรอบผลิต ไม่เปลี่ยนชื่อหรือ identity ข้อมูลเดิม รอบเป็นทางรวม ทำใบ/เตรียมออกดอก/ดอกและผล/เก็บเกี่ยว ไม่ใช่ wizard และไม่บังคับสร้างก่อนจด ดอกต่อผลรุ่นเดิม หลายชุด/รุ่นอยู่พร้อมกัน โรคข้ามรอบได้
- เมนูล่างอยู่หน้าหลักวันนี้และประวัติ โดยจดงานเป็นทางเข้า action ฟอร์ม หน้ารอบ/เรื่อง/ตั้งค่าและหน้าย่อยไม่มีเมนูล่าง ใช้กลับต้นทางจริง; รายละเอียดงานเป็น modal เดียวทั้งแอป
- จดจากประเภทเข้า form ที่ตรงทันที จดจากเรื่องเติมแปลง/เรื่อง/รอบที่มีอยู่และแก้ได้ วันที่แยกวันเดือนปี พ.ศ.; เลือกแปลง ต้น เรื่อง รอบ แท็ก ยา/ปุ๋ยผ่าน modal ค้น/เพิ่มที่เหมาะกับชนิด; เก็บไว้ดูต่อและรูปไม่บังคับ
- ประวัติรายการ/ปฏิทินใช้คำค้น/กรองร่วม ผลลัพธ์แยกแปลง ป้ายวันที่/เส้นไทม์ไลน์/ข้อความหนึ่งบรรทัด; แก้แล้วกลับรายละเอียด วัน กรองและตำแหน่งเดิม ปฏิทินไม่เด้งเมื่อวันว่าง
- รักษาสีสวนยามเช้า โลโก้เดิม Lucide และแนว COPY.md; motion มีจังหวะเดียวตาม DESIGN.md ไม่มีตัวเลขวิ่ง ไม่มีการ์ดสลับเอง และเคารพ reduced motion
- ซ่อนทางเข้าร่างทั่วไปก่อนโดยไม่ลบหรือปิดการเก็บร่าง งานค้างส่ง/ส่งรูปผิดพลาด/ออฟไลน์ยังต้องเห็นตามจริง พฤติกรรมร่างที่สะสมและทางเข้าถาวรต้องทบทวนแยก ไม่เดาว่าเจ้าของยอมให้ลบ

## แนวภาษาที่ใช้ร่วมกัน

ยึด COPY.md ในโครงการ praneet-durianote เป็นคู่มือข้อความทั้งแอป: ภาษาคนทำสวน สั้น ตรงงาน สุภาพ ไม่ใช้ศัพท์ระบบนำหน้าเนื้อหา ตรวจข้อความทุกหน้า รวมฟอร์ม รายละเอียด ตัวกรอง สถานะว่าง/รอ/ผิดพลาด ร่างและรูปค้าง คงความหมายของเลิกตาม คลัง ลบ ข้อสงสัยโรคและข้อมูลที่ยังส่งไม่สำเร็จ เปลี่ยนเฉพาะการแสดงผล ไม่เขียนทับข้อมูลที่เจ้าของจดไว้หรือเปลี่ยนค่าประเภทงานเดิม เกลารอบนี้ภายใน slice 15 ก่อนเริ่มดอก–ผล

## หลักฐานการออกแบบ

กล่องที่ฟีมลองใช้จริงอยู่ใน memory/events/2026/11/04/20261104T113943_praneet_orchard_slice14_delivered.yaml หลักรายต้นและช่องว่างการทดสอบอยู่ใน memory/events/2026/11/07/20261107T210505_praneet_orchard_trees_slice6_delivered.yaml ใช้หลักการร่วมกันโดยเก็บข้อมูลโครงการใหม่แยกจากสวนเดิม

## Slices

- [1. สมุดมือถือจากจดครั้งแรกถึงเปิดประวัติ](slices/1.md)
- [2. ค้นย้อนหลัง กล่องนับวัน และการจัดการแปลงกับต้น](slices/2.md)
- [5. โลโก้และหน้าตาสมุดบนมือถือ](slices/5.md)
- [3. ชั้นยาและปุ๋ยที่ตรวจที่มาได้](slices/3.md)
- [6. กล่องติดตามและไทม์ไลน์รายงาน](slices/6.md)
- [7. จดและแก้งานด้วยตัวเลือกค้นหาและวันที่ พ.ศ.](slices/7.md)
- [8. ประวัติปฏิทินและรายละเอียดงานเดียวกันทั่วสมุด](slices/8.md)
- [9. แถวงานและการใส่กล่องจากรายละเอียด](slices/9.md)
- [10. ไทม์ไลน์งานในกล่องและประวัติชื่อ](slices/10.md)
- [11. จังหวะการเคลื่อนไหวทั่วสมุด](slices/11.md)
- [12. คำเรียกเรื่องที่ติดตาม](slices/12.md)
- [13. ต้นแบบวงจรสวนก่อนสร้างจริง](slices/13.md)
- [14. จดที่เชื่อถือได้ ภาพ และชุดใบต่อเนื่อง](slices/14.md)
- [15. โรคและแมลงรายต้นพร้อมภาพติดตาม](slices/15.md)
- [16. รุ่นดอกต่อผลและเป้าหมายเก็บเกี่ยว](slices/16.md)
- [18. หน้าแรกเห็นงานล่าสุดของแต่ละสวนและจดต่อได้จริง](slices/18.md)
- [19. ไทม์ไลน์สวน จดงาน และเปลี่ยนระยะอย่างชัดเจน](slices/19.md)
- [20. ค้นย้อนหลัง ปักไว้ และกลับจุดเดิมในไทม์ไลน์](slices/20.md)
- [21. ต่อสิ่งที่สังเกตโดยไม่ต้องสร้างกล่องหรือรอบ](slices/21.md)
- [22. เก็บทั้งแอปให้เป็นเส้นทางเดียวกัน](slices/22.md)
- [17. ปิดรอบและย้อนดูประวัติ](slices/17.md)
- [4. การเตือนที่ถึงมือถือและกลับเข้าบันทึก](slices/4.md)
- [23. Landing page และสถานการณ์สาธิตก่อนเริ่มใช้](slices/23.md)
- [24. Pricing, account and Omise PromptPay review](slices/24.md)
- [25. Lite/Pro และความพร้อมก่อนปล่อยคลิป](slices/25.md)
- [26. ลองย้อนดูตาดอกหลังให้น้ำบน Welcome](slices/26.md)
- [27. ลองเทียบรูปติดตามแผลต้นและย้อนดูข้ามฤดูบน Welcome](slices/27.md)
- [28. แชร์เรื่องที่กำลังตามให้เพื่อนเปิดดูและเริ่มจด](slices/28.md)
- [29. พัก · ตั้งพิกัดแปลงและดูฝนวันนี้จากการ์ดสวน](slices/29.md)
- [30. พัก · ดูอากาศรายชั่วโมงและเทียบกับวันทำงานในสวน](slices/30.md)
- [31. เลือกและเปิดดูรายละเอียดกับรูปในไทม์ไลน์ที่แชร์](slices/31.md)
- [32. แนบคำถามและบริบทสำหรับ AI ไปกับลิงก์](slices/32.md)
- [33. สรุปงานสวน Pro และแชร์พร้อมสรุป](slices/33.md)
- [34. ถ่ายตามรูปนี้จากรายละเอียดงาน](slices/34.md)
- [35. สมุดค่าแรง Pro จากจดงานถึงปิดรอบจ่าย](slices/35.md)
- [36. เครื่องคำนวณอัตราผสม](slices/36.md)
- [37. ค่าแรงหนึ่งคนหนึ่งวันข้ามแปลง](slices/37.md)
- [38. วันนี้จดงานแล้วหรือยัง](slices/38.md)
- [39. เลือกรับเตือนจดงานตอนหกโมงเย็น](slices/39.md)
- [40. จัดลำดับงานในวันเดียวกัน](slices/40.md)
- [41. มือใหม่จดงานแรกแล้วกลับมาหาเจอ · 41A–41E](slices/41.md)

## เกณฑ์จาก scenarios ที่เจ้าของรับรอง

ใช้ [SCENARIOS.md](SCENARIOS.md) เป็นเกณฑ์รับจากมุมคนสวนและเป้าหมายจำนวนแตะ. เจ้าของอนุมัติเริ่ม15U พร้อมตรวจและdeploy dev; ขอบเขตเฉพาะหน้าจอร่วมและส่วนที่มีอยู่ S14–20ยังตาม16A/16B/17 ไม่อนุมัติทำDB/ระยะอนาคตใน15U.

Revision 0.26: เจ้าของให้แก้จุดเริ่มนับของ15Uก่อนเดินต่อ สร้างเรื่องจากงานต้องเห็นวันเริ่มและเปลี่ยนก่อนบันทึกได้ เรื่องเดิมไม่มีวันเริ่มเลือกได้ตรงการ์ด/หน้าเรื่อง ไม่เดาย้อนให้เอง งานต่อหรือย้อนหลังไม่เปลี่ยนหมุดเดิม ใช้กรณีกักโศก11พ.ย.เป็นเกณฑ์ทดสอบและdeploy dev.

Revision 0.27: เจ้าของให้ลดการจดตัดใน16Bเหลือวันที่ตัดและน้ำหนักประมาณกิโลกรัมที่ไม่บังคับ เอาการนับลูกออกจากฟอร์ม รายการ รายละเอียด และยอดรวม ตัดรุ่นเดียวหลายครั้งได้ จบรุ่นแยกจากการปิดรอบสวน.

## Navigation and shared entry revision 0.28

Owner chooses สวนของฉัน as a primary bottom destination beside วันนี้, ประวัติ and จดงาน. It groups plots and their named รอบการทำสวน, explained as รวมงานตั้งแต่บำรุงต้นจนตัด; user-created names/identities stay intact. Remove the inline cycle door from Home. All quick, contextual and generic recording entrances render one form with a stable จดอะไร selector and conditional fields. Home presets the choice; generic entry lets the user choose; contextual entry keeps plot/cycle/story. Use จดบันทึก for the action/category, บันทึก for the filter, and ติดตามเพิ่มเติม for relationship choices. Dates, notes, photos and return context survive changing work choice; unsaved generated tracking records must not leak. Existing milestone event identities retain their validation. No new database schema or Slice 17/reminders work is authorized here.

## Whole-app UI review · revision 0.29

เจ้าของให้ agents เทียบภาพต้นแบบกับระบบจริงทั้งแอป รวมสวนของฉัน หน้ารอบ และตั้งค่า. ใช้ [UI-REVIEW.md](UI-REVIEW.md) เป็น inventory หลักฐานและแผนปรับร่วม: หน้าหลัก/หน้าย่อย/task surface, icon+label actions, search single/multi, disclosure พร้อม summary, status/error และการคืน context. เป้าหมายคือหนึ่งชุดส่งมอบ 16U ตาม slice16 ไม่ใช่แก้และdeployทีละภาพ. UI-FLOW/SCENARIOS และ product DESIGN/COPY ต้องสอดคล้อง. คำสั่งรอบนี้ครอบคลุมตรวจและอัปเดตเอกสาร ไม่เริ่มโค้ด/DB/deploy; ขั้นลงมือรอคำสั่งเจ้าของ.

## Single Back control · revision 0.36

Owner requests one Back per page across the app. Keep bottom outlined Back on contextual action pages and entry/edit forms; remove their duplicate header Back. Preserve top Back where no bottom Back exists, including settings and scoped History. Existing return context and draft protection remain required. Implement, verify and deploy as a16U correction, not whole-slice acceptance.
