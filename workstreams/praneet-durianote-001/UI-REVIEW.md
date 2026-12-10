> Current authority: revision0.38 [CONTEXT-FEED.md](CONTEXT-FEED.md). Context-first semantic actions, grower-owned names and no required cycle setup supersede conflicting earlier proposals. UI concepts await owner review.

# ตรวจ UI ทั้งระบบและแผนปรับร่วม · revision 0.29

> Current authority: revision0.37 [CONNECTED-JOURNAL.md](CONNECTED-JOURNAL.md) and product DESIGN.md supersede conflicting primary UI/flow priorities below. Earlier material remains historical implementation/context; no new implementation or deployment is authorized by the design checkpoint.

## ขอบเขตและหลักฐาน

เจ้าของให้เทียบภาพต้นแบบกับระบบจริงทั้งแอป รวมสวนของฉัน หน้ารอบ และตั้งค่า และอัปเดตแผนก่อนเริ่มแก้จริง. เอกสารนี้เป็นผลตรวจและเป้าหมายที่เสนอ ไม่ใช่หลักฐานว่า UI ถูกแก้หรือ deploy แล้ว. ตรวจ source ที่ product `4472cdef7c1e474dd5bfded484c5bac52f2d9c9e`; agents สามส่วนตรวจฟอร์ม/รายละเอียด/ประวัติ, สวน/วงจร/เรื่องติดตาม, ตั้งค่า/จัดการ/สถานะ. Parent ตรวจ source ร่วมและเว็บ dev ในสมุดตัวอย่างเฉพาะตั้งค่า แปลงและต้น ชั้นยา ไม่แก้ข้อมูลเจ้าของ. ภาพมือถือของเจ้าของยืนยันอาการในรายละเอียด ตัวกรอง สวนของฉันและรอบ. ภาพ generated เก็บเป็น reference ส่วนตัว `.assets/durianote/mobile-ui-review/proposal-reference.png`.

ภาพต้นแบบเป็นแนวทาง ไม่ใช่สัญญาทุก pixel: ใช้โลโก้จริงเดิม ไม่รับรูปทุเรียนที่ generator แต่งเพิ่ม; ไม่ย้อนชื่อหมวดเป็น “รอบสวน”; single-select ไม่ต้องมี Back + Cancel + ยืนยันพร้อมกัน; ไม่ซ่อนสถานะผิดพลาด/ค้างส่งเพื่อให้หน้าโล่ง. โครงและ copy ล่าสุดอยู่ product DESIGN.md/COPY.md; เกณฑ์ผู้ใช้เดิม S01–S26 ยังใช้.

## ต้นเหตุร่วม

1. `web/journal.css:83` เลื่อน dialog ทั้งใบ; `web/journal.js:264` รวม header, body และ submit ใน form เดียว. รายการเลือกยังมี scroll ซ้อน (`journal.css:112,178,323`). ปุ่มหายจึงเกิดได้ทั่วแอป.
2. `.link, .between > button` ที่ `journal.css:78` ทำปุ่มภายในเป็นขีดเส้นใต้แบบกว้าง ๆ; `journal-ui.js:6` ยังเดาไอคอนจากข้อความ แทนการระบุบทบาท action.
3. ฟอร์มกลางมีแล้ว แต่ presentation ของ single-select แยกกันระหว่าง `entry-controls.js:23`, `journal-history.js:48`, `tracking-home.js:46`.
4. การจัดข้อมูลยาวไม่มีมาตรฐานเดียว บางรายการค้นได้แล้ว บางส่วนแสดงทุกอย่างตั้งแต่แรก. เปลี่ยนทุกลิงก์เป็นปุ่มใหญ่โดยไม่จัดลำดับจะยังรกเหมือนเดิม.
5. DESIGN.md มีข้อกำหนด nav เก่าสามปุ่มและ modal แบบเก่าค้างขัดกับส่วนท้าย revision 0.28; revision นี้ต้องแก้ข้อความที่เป็นแหล่งอ้างอิงเดิม ไม่เพียง append ข้อยกเว้นอีกชั้น.

## โครงร่วมสามแบบ

- **หน้าหลัก:** วันนี้ / สวนของฉัน / ประวัติ มีเมนูล่างเดิมสี่ทางเข้า (จดงานเป็น action). เนื้อหาเลื่อนหนึ่งพื้นที่ ไม่มี footer งานซ้อนเมนูล่าง.
- **หน้ารายละเอียดสวน/เรื่อง/ตั้งค่า:** หัวพร้อมกลับต้นทางจริง กลุ่มข้อมูลและ action มีลำดับเดียวกัน ไม่แสดงเมนูล่าง. หัวไม่ซ้ำโลโก้ใหญ่+คำอธิบาย+ชื่อหลายชั้นจนกินพื้นที่มือถือ.
- **พื้นที่ทำงาน:** ฟอร์ม รายละเอียดงาน ตัวกรอง ตัวเลือกยาว จัดการยา/รูป/ข้อมูลขัดแย้ง ใช้พื้นที่เต็มมือถือ หัวคงที่ เนื้อหาเลื่อนหนึ่งพื้นที่ ปุ่มงานหลักคงที่เมื่อจำเป็น. Desktop ใช้ขนาดเหมาะกับเนื้อหา. กล่องยืนยันสั้นยังใช้ dialog เล็กได้. เปลี่ยนขั้นภายในแทนซ้อนกรอบหลายใบ; ปิดแล้วคืน context.

## รายการปรับครบทุกพื้นที่

| พื้นที่ | สิ่งที่พบในระบบจริง | เป้าหมายร่วม / สิ่งที่ใช้ต่อ |
|---|---|---|
| วันนี้ | เมนูหกปุ่มและการ์ดตามเรื่องมีแล้ว; view filter ใช้ radio scroll (`tracking-home.js:23–54`) | คงเมนู/ตัวเลข/ดูเพิ่ม; เปลี่ยนตัวกรองเป็น task surface, สรุปทุก filter ที่มีผล; ค้นชื่อเรื่องที่ติดตามแยกความหมายจากค้นบันทึกเก่า |
| สวนของฉัน | แสดงทุกแปลงทุกรอบ พร้อมเพิ่มรอบ/จดซ้ำทุกแปลง ไม่มีค้น (`leaf-ui.js:36–39`) | ค้นชื่อแปลงหรือรอบ; แถวแปลงกระชับและจำนวนรอบ แตะขยายดูรอบ; ผลตรงคำค้นเปิดให้เห็น. รอบแสดงชื่อจริง/วันเริ่มเท่านั้น ไม่เดาว่า active จากลำดับ. จัดการ/เพิ่มรอบ/จดงานเป็น action มีคำกำกับภายในบริบท; เพิ่มแปลงทางเข้าชัดหนึ่งจุด; รายการมากใช้จำนวนและดูเพิ่ม |
| หน้ารอบ | เรื่อง active ซ้ำใน non-leaf; หมวดระยะเป็นปุ่มกระจัดกระจายและแผงว่างใหญ่ (`leaf-ui.js:41–43`) | หัวชื่อรอบ+แปลง+วันเริ่ม → action จดงาน/จัดการ → กลุ่มหมวดแบบเดียวกัน → เรื่องติดตามครั้งเดียว → งานในรอบที่ค้นได้. หมวด ทำใบ / เตรียมออกดอก / ดอกและผล / โรคและแมลง เป็นทางเข้าดูข้อมูล ไม่ใช่ขั้นบังคับ. หมวดว่างใช้แถวสั้นพร้อมทางเริ่ม ไม่ใช้กล่องว่างใหญ่ |
| ทำใบ | มี chapter ต่อเนื่องและ chooser ค้นแล้ว แต่แต่ละชุดแสดงงานทั้งหมด (`leaf-ui.js:20–33,85–94`) | รักษาชุดล่าสุด/ชุดเก่าและ motion; action/disclosure/list ร่วม; ค้นและดูเพิ่มเมื่อยาว; กลับแล้วคืนชุด/แผงที่เปิด |
| เตรียมดอก / รุ่นดอก–ผล | รายการรุ่นไม่มีค้น รายละเอียดซ้อน target/ยอดตัด/หลายปุ่ม (`flower-ui.js:12–25`) | detail เรื่องร่วม แยกพัฒนาการที่จดจากอายุและวันเป้าหมาย; action หลักหนึ่งอย่าง กลุ่มรอง icon+label; สรุปยอดตัด/เป้าหมายย่อได้แต่ฐานนับสำคัญยังเห็น; ค้นรุ่นและงาน |
| โรค / เรื่องอิสระ | โรคค้นได้แล้ว แต่หลาย action ต่อกัน; เรื่องทั้งหมด/คลังไม่ค้น (`disease-ui.js:18–30`, `journal.js:77–82,219–225`) | ใช้ detail shell ร่วม; จดอาการ/จดที่ทำ/เทียบรูปชัด; ความสัมพันธ์ครั้งก่อน–ถัดไปเป็น relation row; timeline เดิมและหมุดนับวันใช้ต่อ; ค้นและดูเพิ่มทุก collection ที่โตได้ |
| ประวัติ / ปฏิทิน | โครงเดิมใช้ได้ แต่ filter ใช้ picker คนละแบบ (`journal-history.js:10–18,48–55`) | คงป้ายวัน เส้น timeline ปฏิทินไม่เด้ง รายละเอียดบรรทัดเดียว; filters/search แบบร่วม; คืนวัน/คำค้น/กรอง/ตำแหน่งหลังแก้ |
| จด / แก้ | form กลางมีแล้ว optional ทุกส่วนเปิด และ save ท้ายเนื้อหา (`journal.js:145–154`, `journal.css:326`) | ช่องหลัก/required เปิดอยู่; จดเพิ่ม รูป ติดตาม/รอบ/แท็กพับได้พร้อมสรุป; footer คงที่; error เปิดส่วนที่ผิดและ focus; draft/photo identity และ contextual presets ใช้ต่อ |
| รายละเอียดงาน | note/items/photos/ความสัมพันธ์ยาว; picker แทน DOM ของ dialog (`journal.js:157–182`, `journal-ui.js:30–38`) | detail เดียวทุกทางเข้า; วัน/ผ่านมากี่วัน/งาน/แปลงเด่น; note preview+อ่านต่อ; ปริมาณสำคัญไม่ถูกซ่อน; action ติดตาม/ดูรอบ/ประวัติเป็นชุด icon+label; แก้ไขคงที่; เอาออกอยู่จัดการและอธิบายไม่ลบงาน |
| รูป / เทียบ / กู้คืน | หัวรูปที่จดไว้/ไม่บังคับโผล่ในอ่าน; ลิงก์จัดการและรูปยาว (`photo-ui.js:11–30,52–64`) | ใช้ รูป; read mode สรุปจำนวน ไม่บอกไม่บังคับ; เพิ่ม/ถ่ายใช้ icon+label; เทียบรูปมีวันที่สองฝั่ง; รูปที่นำออก/รูปค้างส่งยังบอกสถานะ; error/pending ไม่ถูก accordion ซ่อน |
| ตั้งค่า | flat rows ไม่มีหมวดหน้าที่ และทางเข้ารอบชื่อซ้ำ (`journal.js:233–235`) | แบ่ง บัญชี / จัดการสวน / ข้อมูลในเครื่อง / สมุดตัวอย่าง; row icon+ชื่อ+สรุป+chevron; logout แยกท้าย; ถ้ามีทางเข้าสวนให้ใช้ชื่อ สวนของฉัน เดียวกัน ไม่สร้าง hub อีกแบบ |
| แปลงและต้น | ทุกแปลง/ต้นแสดงพร้อมแก้/เอาออก ไม่มีค้น (`journal.js:228–238`) | ค้นได้ แถวแปลงสรุปจำนวนต้น → ดูต้นในแปลง; action จัดการเฉพาะรายการ ไม่วางลบเด่นทุกแถว; ซ่อนแปลงต้องรักษาประวัติ |
| ชั้นยา / ปุ๋ย | search เดิมมีแล้ว แต่ cards ยาวและ edit/delete link (`catalog.js:30–67`) | คงแท็บและ search; compact rows ชื่อ/กลุ่ม/สถานะ; detail และ editor task ร่วม; ยา/ปุ๋ยยังคนละข้อมูล; สารสำคัญเพิ่มหลายรายการพับได้แต่ชื่อ/field สำคัญเปิด |
| เลือก / เพิ่ม / คัดลอกยา | เลือกหลายตัว/เพิ่มแล้วกลับมีแล้ว แต่ nested scroll (`catalog.js:69–86,123–141`) | shared multi-select พร้อมจำนวน; เพิ่มแล้วกลับรักษา keyword/selection/ปริมาณ; source วัน/แปลงชัดก่อนคัดลอก; ไม่เปลี่ยนเป็น single-select |
| คลัง / จัดการเรื่อง | action หลายความหมายรวมยาว; name history อยู่ท้าย (`journal.js:418–433`) | กลุ่มจัดการ / ประวัติชื่อ / การนำออก; unpin / เลิกตาม / คลัง / ลบแยกกัน; ค้นคลัง/คืนเรื่องได้ |
| งานค้าง / conflict / logout | generic long modal และ status link (`journal.js:34–41,293–311,351–379`) | visible status+จำนวนและทางเข้าตั้งค่า; task surface เดียวกัน; เปรียบเทียบก่อนแทนข้อมูล; ห้ามซ่อน error หรือแสดง local เป็นส่งสำเร็จ; logout แจ้งงาน/รูปค้างตามกติกาเดิม |
| Login / loading / error | helper/skeleton มีอยู่ (`auth.js:28–97`) | action/spacing/status/motion ร่วม; Google หลักเดียว, retry หลักในข้อผิดพลาด; skeleton ตามโครงใหม่ ไม่สร้างชุดanimationอีกแบบ |

## ตั้งค่าตามหน้าที่

บัญชี: avatar / ชื่อ / อีเมล → จัดการสวน: แปลงและต้น, ชั้นยาและปุ๋ย, เรื่องที่ติดตามทั้งหมด, คลัง → ข้อมูลในเครื่อง: งานค้างส่ง, รูปค้างส่ง, ร่างที่เขียนค้าง พร้อมจำนวนที่มีจริง → สมุดตัวอย่าง → ออกจากระบบ.

ไม่เอาร่างกลับมาเป็นแถบรกหน้าแรก แต่สถานะส่งไม่สำเร็จต้องเห็นในหน้าที่ใช้อยู่และพื้นที่ทำงาน ไม่ซ่อนหลัง overlay. แถวข้อมูลในเครื่องต้องระบุขอบเขตเครื่องนี้ ไม่สื่อว่าเป็น backup บน server.

## ชิ้นส่วนที่จะปรับร่วมครั้งเดียว

1. Page/task shell และ return context: header/body/footer, keyboard/safe area, focus, Back/Close.
2. ActionButton / action group: primary, secondary, row navigation, management/destructive; รับ icon+label ชัด ไม่เดาจากข้อความ. ใช้ Lucide เดิม ไม่เพิ่ม library UI ทั้งชุด.
3. SearchSelect: single explicit row tap / multi check+ใช้ที่เลือก(N); recent/selected, no-match, create when allowed, cancel. Short fixed lists เช่นหน่วยไม่ต้องค้น.
4. DisclosureSection: count/value summaries, remember expansion, error auto-open; อย่าแบ่ง accordion ทุกช่อง.
5. SearchableCollection: query/filter/count/empty state/ดูเพิ่ม; selected item ไม่หายเมื่อ query เปลี่ยน; ไม่เพิ่ม infinite scroll เป็นค่าเริ่มต้น.
6. RecordDetail / PhotoSection / RelationRow / TrackingMetric / shared timeline: เนื้อหาตาม domain แต่โครง/จังหวะเดียวกัน.
7. Status/validation/loading: error และงานค้างยังเห็น แม้ส่วนอื่นพับ; reduced-motion; focus และการอ่านด้วยเครื่องช่วย.

คง Vite + JavaScript, CSS tokens สีครีม/เขียว/ส้มเดิมและโลโก้จริง. ใช้ motion สั้นร่วม ไม่เพิ่มเด้ง/parallax/number animation. การเป็นเว็บบนมือถือยังต้องทดสอบ keyboard/browser Back จริง ไม่อ้างว่าได้ native behavior อัตโนมัติ.

## ลำดับลงมือเป็นหนึ่งชุดส่งมอบ · 16U

เป็น checkpoint UI ภายใน slice 16 ไม่เพิ่มเลข slice และไม่เดินเข้า17/4ในงานนี้. ลำดับภายในเพื่อควบคุมความเสี่ยง ไม่ใช่ deploy แก้ภาพละจุดให้เจ้าของไล่ตาม.

- **A — รากร่วม:** ปรับ shell/action/search/disclosure/navigation/status พร้อมสถานะ empty/loading/error; ทดสอบ form/detail representative ที่ข้อมูลยาวก่อนย้ายทุกหน้า.
- **B — ย้ายทุก consumer:** Home/สวน/รอบ/ทำใบ/เตรียมดอก/ดอกผล/โรค/history/form/detail/photos และตั้งค่า/ชั้นยา/คลัง/offline/conflict ใช้ชุดเดียวกัน. ใช้ตารางด้านบนตรวจ coverage ไม่ปล่อย modal เดิมตกค้าง.
- **C — ตรวจทั้งเส้นทาง:** S01–S26 ที่มีแล้วและ U01–U12; เทียบการนับวัน/context/จำนวนข้อมูลก่อนหลัง; no duplicate data; audit remaining links/dialogs.
- **D — ส่งชุดเดียว:** configured build, staged deployment, ทดสอบเว็บ dev ด้วยข้อมูลแยก, Android keyboard/text/photo acceptance, closeout พร้อมข้อจำกัดจริง. ไม่ปิด16หรืออ้าง owner acceptance จาก browser แทน.

คำสั่งปัจจุบันอนุมัติ audit และอัปเดตแผน/มาตรฐานเท่านั้น. เริ่ม refactor และ deploy เมื่อเจ้าของสั่งเดินงาน. ไม่เปลี่ยน DB/retention/auth/สิทธิ์ ไม่ seed/ล้างสมุดจริง ไม่เพิ่ม billing/AI/เตือน/ปิดรอบใน UI refinement.

## กติกาข้อมูลที่ห้ามเปลี่ยนเพราะหน้าตา

หนึ่งงานเป็นต้นฉบับเดียว แม้หลายเรื่อง; รอบรวมงานโดยตรงและผ่านเรื่องโดยไม่ซ้ำ. เรื่องอยู่แปลงเดียว; โรคข้ามรอบได้. ชุดใบ/รุ่นพร้อมกันได้ ไม่บังคับเส้นขั้นเดียว. งานย้อนหลังไม่ reset หมุด. รุ่นดอกต่อผล identity เดิม; วันบาน/ปัดต่างกัน; target ไม่รับรองพร้อมตัด. ตัดหลายครั้ง kg optional, unknown ไม่เท่าศูนย์; จบรุ่นไม่ปิดรอบ. ปัก/เลิกตาม/คลัง/ลบไม่ใช่คำเดียวกัน. ไม่เปลี่ยนชื่อ/โน้ตผู้ใช้ตาม copyใหม่.

## ฐานอ้างอิงการออกแบบ

- Apple Scroll views: https://developer.apple.com/design/human-interface-guidelines/scroll-views — หลีกเลี่ยง scroll ซ้อนทิศเดียว.
- Apple Sheets: https://developer.apple.com/design/human-interface-guidelines/sheets — งานเฉพาะบริบท, หนึ่ง sheet, ทางออกชัด; งานซับซ้อนพิจารณา full screen.
- Material Dialogs: https://github.com/material-components/material-components-android/blob/master/docs/components/Dialog.md — แยก confirmation สั้นกับงานเต็มมือถือ.
- W3C Combobox: https://www.w3.org/WAI/ARIA/apg/patterns/combobox/ — searchable single-selection, semantics/keyboard; ใช้ explicit selection ไม่ auto-commit จากการพิมพ์.
- TrueMoney เป็นความตั้งใจด้านความคุ้นเคยของเจ้าของและภาพเผยแพร่เท่านั้น ไม่ได้ทดสอบแอป native TrueMoney หรือคัดลอก flow การเงินจริงมาใช้.

## ขอบเขตความมั่นใจ

ครบเชิง inventory/source coverage ไม่ใช่ทุก flow ผ่านการกดจริงแล้ว. Parent browser ตรวจสามหน้ารองข้างต้น; หน้าสวน/รอบอาศัย source และภาพเจ้าของ. Android 200% text, keyboard, camera, offline/live private-photo, storage/backup/retention/scale และข้อจำกัด security/migration/protocol เดิมยังต้องตรวจตาม checkpoint จริง. ข้อเท็จจริง deployment ยังคงอยู่ closeout ก่อนหน้า ไม่บันทึกว่าทำ UI ใหม่แล้ว.

## เพิ่มเติม revision 0.30

รายละเอียดสวนของฉันและการจดใช้ [FLOW-RESEARCH.md](FLOW-RESEARCH.md): แสดงรอบล่าสุดต่อแปลงก่อน พับรอบก่อนแต่ค้นพบได้; latest ไม่เท่ากับ active. 16Uรวม explicit start/tracking defaults และ F01–F08 เพิ่มจากงาน presentation เดิม. ไม่รวม batch recording.

## คุณภาพหน้าตาระบบจริง · revision 0.31

เจ้าของเห็นว่าภาพเสนอมีคุณภาพกว่าระบบจริง จึงยกระดับ16Uจากแก้ความสม่ำเสมอไปสู่การออกแบบและประกอบทุกหน้าด้วยมาตรฐานเดียว. หลักฐานเดิมรองรับว่า controls/actions/spacing ยังแยกหลายรูปแบบ; ไม่อ้างว่าตรวจ live เพิ่มในรอบเอกสารนี้. ภาพสี่หน้าที่เจ้าของชอบเก็บที่ .assets/durianote/mobile-ui-review/flow-quality-reference.png. ภาพเป็น visual direction ไม่ใช่ข้อกำหนด pixel-perfect: โลโก้จริง, หนึ่งทางเข้า avatar/ตั้งค่า, วันและคำจริง, Lucide และกติกาข้อมูลมีอำนาจเหนือภาพที่เจน.

### เกณฑ์หน้าตาที่ต้องได้

- บุคลิก modern orchard utility: ครีมอุ่น เขียวเข้ม sage ส้มเน้นเล็กน้อย; ข้อมูลสำคัญเด่นด้วย typography และพื้นที่ว่าง. ดูเป็นแอปที่ออกแบบเสร็จ ไม่เป็นชุดฟอร์ม browser ต่อกัน.
- ใช้ semantic tokens กลางสำหรับสี/ระยะ/type/radius/elevation/motion และ shared primitives. ห้ามปรับแต่ละหน้าด้วย CSS override สะสมหรือเพิ่ม library/framework เพียงเพื่อความสวย.
- องค์ประกอบที่ทำให้ภาพดูดีต้องทำจริง: icon+label จังหวะเดียว, ปุ่มหลัก/รองชัด, card padding สมดุล, หัวข้อและตัวเลขนับวันเด่น, แถวข้อมูล compact และแนวข้อความตรงกัน, ขอบบางตามหน้าที่และเงานุ่มเฉพาะชั้นลอย. ไม่เพิ่มกรอบทุกข้อความหรือ pill ทุก action.
- หก shortcut เป็นชุดเดียว; วันนี้เน้นเรื่องที่ตาม; สวน/รอบใช้ hierarchy และ disclosure; ประวัติใช้ timeline เดิม; form/detail ใช้ task shell; ตั้งค่าเป็นหมวดและ navigation rows. ทุกหน้าใน inventory18กลุ่มใช้รากเดียว รวม error/empty/offline/photos/conflict.
- controls มี default/pressed/focus/selected/disabled/loading/error ตามหน้าที่, ไม่ใช้สีอย่างเดียวบอกสถานะ. ข้อมูลจริงยาวต้องไม่ทำโครงพัง; หน้าตายังคงคุณภาพเมื่อมี0/1/100รายการ.

### ลำดับและการรับงาน

Aเพิ่ม design foundation และหน้ารวมส่วนประกอบแบบ dev-only โดยใช้รากเดียวกับแอป → ทำหน้า representative วันนี้/จด/รายละเอียดให้เห็นเป็น rendered reference → Bนำไปใช้ทุก18กลุ่ม → Cตรวจ S/U/F และ V → Dส่ง dev ชุดเดียวพร้อมหลักฐานก่อน/หลัง. หน้ารวมไม่เป็นเมนูผู้ใช้และไม่ใช้ข้อมูลจริง. ไม่ต้องขออนุมัติทุก component หลังเจ้าของสั่งลงมือ แต่ต้องรายงานความต่างจากต้นแบบและแก้ quality gap ก่อนส่ง.

การส่งต้องแนบภาพ browser จริงที่viewportและfixtureเดียวกัน ไม่ใช้ภาพเจนเป็นหลักฐานว่า implementationเสร็จ. ตรวจหน้าหลัก4หน้า รายละเอียด ตัวเลือก ตั้งค่า และหน้าข้อมูลยาว; ตรวจ coverage ของทุก18กลุ่ม. สีและฟอนต์จากcomputed styles/contrast, layoutจากภาพ, interactionจากการกดจริง. ไม่อ้างผ่านWCAGทั้งมาตรฐานเพียงเพราะตรวจบางข้อ.

### ฐานมาตรฐาน

- Apple HIG Buttons: https://developer.apple.com/design/human-interface-guidelines/buttons — hierarchy, spacing, pressed state, label และ feedback. ประยุกต์กับเว็บ ไม่อ้างว่า CSS px เท่ากับ native pt.
- W3C Contrast: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html — ข้อความทั่วไป4.5:1 ข้อความใหญ่3:1; วัดคู่สีจริง ไม่ดูจากภาพด้วยตา.
- W3C Reflow: https://www.w3.org/WAI/WCAG22/Understanding/reflow.html — ตรวจ320 CSS pxและการขยายข้อความ; รักษาข้อมูล/การใช้งาน ไม่บังคับเลื่อนสองทิศในเนื้อหาทั่วไป.
- W3C Target Size: https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum — AA24pxพร้อมข้อยกเว้น ไม่ใช่48px. โครงการเลือก48pxสำหรับcontrolsหลัก และ44pxขั้นต่ำทั่วไปเป็นมาตรฐานใช้นิ้วของเราเองที่เข้มกว่าเกณฑ์ขั้นต่ำ.
- Material3เป็นแหล่งแนวทางเสริม ไม่ใช้เป็นข้ออ้างการตรวจครบ: หน้า states ต้องใช้JavaScriptและไม่ได้อ่านเนื้อหาฉบับเต็มในการค้นรอบนี้. ไม่มีมาตรฐานชื่อ “frontier” ที่ตรวจรับได้โดยตัวมันเอง จึงแปลงเจตนาเป็นเกณฑ์วัดด้านบน.


## Browser feedback proposal · revision 0.34

Scope: seven owner browser comments after navigation delivery. This section is proposed implementation intent, not evidence of changed live UI. Group comments2/5/6 as one shared command-menu defect and3/7 as one round information hierarchy change.

### Shared controls

1. Home search is one composite control. Remove the input's nested border/outline/shadow when clicked or touched; retain its caret. Keyboard focus is indicated on the outer search container only, never double-framed. The blue browser annotation is not app styling and must not be implemented or removed as if it were.
2. Back uses one outlined secondary-button primitive with left chevron and label, horizontally arranged. Use it in sticky top navigation, contextual bottom bars and entry footer, with clear parent names in the header. Preserve route behavior; do not turn Back into discard or Home.
3. Management opens a compact contextual menu: desktop max-width360px, mobile compact bottom sheet with one dismissal control. Title names the context (จัดการรอบ / จัดการเรื่อง). Actions are left-aligned icon+label rows with optional short subtext, no individual pill outlines or right alignment; minimum48px target. No green full-width Close or duplicate Cancel+Close. A single command uses the same compact menu. Keep dangerous commands separated and original confirmation/recovery semantics. Do not add another nested จัดการเรื่อง layer: expose the relevant actual commands together where feasible, preserving existing validation.

### Round page hierarchy

- Retain round title, plot, start date and small category entry points. Main content becomes “ไทม์ไลน์รอบนี้”, replacing the flat “เรื่องในรอบนี้” collection.
- Vertical nodes represent actual dated starts/milestones and tracked subjects in this round: leaf sets, preparation/stress, disease observations, flower cohorts and fruit milestones. No obligatory sequence or automatic stage advancement; disease and multiple leaf/flower cohorts can overlap.
- Latest dated node first, with date, actual label, elapsed days and work count visible while collapsed. Expand latest by default, earlier nodes collapsed; allow independent expand/collapse and collapse-all using existing motion/reduced-motion rules. Expanded preview shows up to3 linked works and a clear route to that subject. Use existing shared detail for work clicks.
- Untracked explicit preparation/milestone records still belong to the round timeline. Avoid rendering the same start as both a subject and a standalone duplicate. An ordinary note is not promoted to a milestone by keywords. Subjects without a known anchor date go into a clearly labelled undated group; never substitute creation time or latest care work. Closed/archived subjects remain accessible as round history.
- “งานในรอบนี้” is secondary: keyword search plus a compact filter trigger (work type and date range; plot/round scope fixed and visible). Show at most3 matching works, one-line summaries, matched count and “ดูทั้งหมด (N)”. Empty results give clear reset action within round scope.
- View-all opens History list mode scoped to the exact cycle, its plot, query, work type and date range. Do not accidentally inherit an unrelated selected calendar day. List/calendar toggles keep cycle scope. User can explicitly clear/change scope in History. Back restores the round's filters, expanded timeline and scroll position. Editing a result keeps that history context.
- Source gap: current journal-history.js filters plot/type/tag/query but not cycle. Extend shared state/filter/navigation instead of faking a round with date or plot filtering. Use cycleEntries membership semantics (direct cycle or a linked subject's cycle), deduplicate by entry identity. No data migration planned.

### Acceptance before dev delivery

C01: mouse/touch search has no nested focus frame; keyboard Tab still identifies focus on outer control.
C02: header/footer/form Back uses same outlined primitive, unchanged return destinations and visible target names.
C03: management menus with1/2/many/long Thai actions align left, fit320px, have48px targets, one dismissal and no nested redundant menu.
C04: timeline handles zero/one/many subjects, unknown anchors, simultaneous disease/leaf cohorts and closed/archived history; no inferred milestones or duplicate starts.
C05: expand/collapse keeps reading position and reduced-motion behavior; shared details remain one surface.
C06: round preview capped3 after filters; view-all exact count/scope with two rounds in one plot and duplicate membership tested. Calendar/list and edit-return preserve scope; Back restores round filters and expansion.

No claim of complete16U acceptance. Physical Android keyboard/font/camera and preceding operational caveats remain in closeouts.

## Approved refinement · revision 0.35

Supersedes0.34 round work preview: remove general work list entirely and retain only exact-cycle History entrance. Two-level timeline previews are linked works inside each chapter, with3 initially and incremental expansion; they are not a second general jobs section. Phase cards use titles plus short purpose/benefit subtitles. Recorded active subjects and the newest explicit development event are separate from latest routine care work; neither implies automatic stage completion. All seven browser control comments remain in scope. C06 now checks the scoped History entrance directly, with no general preview requirement.
