# 567319-labs — แล็บประกอบการสอน 567 319 Pharmaceutical Engineering

แล็บ 3 ชุดสำหรับห้องเรียน (ทำงานเป็นคู่ บทบาท: คนขับรันโค้ด / คนตรวจอ่านผลและตั้งคำถาม สลับกันทุกส่วน)
เปิดแต่ละไฟล์ใน Google Colab (`File → Open notebook → GitHub` หรือปุ่ม "Open in Colab" จากสไลด์ประกอบการสอน) แล้วกด **Run All** — ไม่ต้องติดตั้งอะไรเพิ่ม และไม่ต้องใช้ชื่อจริง

| ไฟล์ | หัวข้อ | เวลาที่ใช้ | ข้อมูล/โมเดล (โหลดอัตโนมัติในโน้ตบุ๊ก) |
|---|---|---|---|
| `lab1_cnn_tablet.ipynb` | Tiny CNN จำแนกภาพเม็ดยา ปกติ/ผิดปกติ | 12 นาที | ชุดย่อย PharmaVision ในโฟลเดอร์ `data/lab1/` (200 ภาพ) |
| `lab2_nlp_ade.ipynb` | TF-IDF + Logistic Regression กับข้อความ ADE | 10 นาที | ADE Corpus V2 (SetFit) — ดาวน์โหลดจาก Hugging Face ในโน้ตบุ๊ก |
| `lab3_chemberta_esol.ipynb` | SMILES → ChemBERTa (fine-tuned) → ทำนาย logS | 12 นาที | ESOL (DeepChem CSV) + checkpoint `khanfs/ChemSolubilityBERTa` |

## สิทธิ์การใช้งานและที่มา (Licences & credits)

- **PharmaVision** (ชุดภาพเม็ดยาใน `data/lab1/`, Train/Test ตามต้นฉบับ): Mahmood, Tahir — Zenodo record 22773411, DOI `10.5281/zenodo.22773411`, **CC BY 4.0**. รายละเอียดรายไฟล์ (split/class/sha256) ใน `data/lab1_manifest.csv`
- **ADE Corpus V2** ผ่าน `SetFit/ade_corpus_v2_classification`: สิทธิ์แจกจ่ายต่อไม่ระบุไว้ — โน้ตบุ๊กดาวน์โหลดจากต้นทางเองตอนรัน ไม่มีการแนบข้อมูลใน repo นี้
- **ESOL** (`delaney-processed.csv`, DeepChem): ดาวน์โหลดในโน้ตบุ๊กตอนรัน ไม่แจกจ่ายต่อ
- **ChemBERTa base** (`seyonec/ChemBERTa-zinc-base-v1`): โหลดผ่าน Hugging Face ตอนรัน (การ์ดโมเดลไม่ระบุสิทธิ์แจกจ่ายน้ำหนัก — ไม่แนบไฟล์น้ำหนักใน repo)
- **ChemSolubilityBERTa** (`khanfs/ChemSolubilityBERTa`): MIT ตามการ์ดโมเดล — โหลดผ่าน Hugging Face ตอนรัน
- โค้ดและข้อความใน repo นี้: MIT License (ดู `LICENSE`) — ไม่ครอบคลุมข้อมูล/น้ำหนักของบุคคลที่สามข้างบน

> ข้อจำกัดสำคัญอ่านในแต่ละโน้ตบุ๊ก: Lab 1 เป็นระบบสาธิตเพื่อการเรียน ไม่ใช่ QC ที่รับรอง · Lab 2 ไม่เข้าใจขอบเขตคำปฏิเสธโดยตรง · Lab 3 ทำนาย aqueous solubility (log S) ไม่ใช่ dissolution และผลบนโมเลกุล ESOL เป็น demonstration ไม่ใช่การประเมินอิสระ
