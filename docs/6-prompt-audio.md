อ่านไฟล์ในโปรเจกต์แล้ว ได้ภาพเกมชัดเจนครับ: **Detonator 360** = Minesweeper 3D บนทรงกระบอกที่หมุนได้ 360° สไตล์ระเบิดทัพพิก-sci-fi (ตัวเลข 7-Segment นับถอยหลัง 3→2→1→0, ไฟแดง, คาร์บอนไฟเบอร์ / กันเมทัล) เลยตั้งโทนให้เป็น **industrial thriller + ticking countdown** ไม่ใช่เพลงแอ็กชันทั่วไป

---

## Prompt หลัก (วางใน Suno / Udio — Custom Mode ช่อง *Style of Music*)

```text
[Inst] Instrumental only, no vocals, no lyrics, no choir, no speech. Dark industrial cyber-thriller game soundtrack for a 360-degree bomb-defusal puzzle. 136 BPM, relentless driving pulse, seamless loopable bed. Layering: mechanical ticking clock and Geiger-counter clicks, metallic industrial percussion, distorted pulsing analog synth bass, tense staccato spiccato strings, urgent 16th-note modular arpeggio with subtle circular stereo swirl, deep sub-bass drone, occasional glitchy static bursts. Cold, claustrophobic, high-stakes, adrenaline-fueled suspense. Persistent rising tension with no big cathartic release. Tight dry mix, strong low-end, no intro build, no fade-out, designed to loop under gameplay.
```

**Negative prompt / คำที่ให้หลีกเลี่ยง**
```text
vocals, singing, lyrics, rap, spoken word, vocal chops, choir, bright major key, cheerful, uplifting, acoustic guitar, lush ambient pads, big cinematic crescendo, fade out
```

---

## เวอร์ชันสั้น (สำหรับ MusicGen / Loudly / ตัวที่จำกัดความยาว)

```text
Instrumental dark industrial thriller game loop, 136 BPM, ticking clock, Geiger clicks, pulsing distorted synth bass, metallic percussion, staccato strings, urgent 16th arpeggio, sub-bass drone, bomb defusal tension, no vocals, seamless loop
```

---

## Prompt เสริมสำหรับจังหวะในเกม (แนะนำให้ทำแยก 3 คิว)

| สถานะ | Prompt |
|---|---|
| **นับถอยหลัง 3→2→1→0** | `Instrumental, accelerating mechanical ticking every beat, rising pitch synth tension, heartbeat sub-bass, metallic snare roll, 3-second intense build, hard abrupt cut at the end, no vocals` |
| **ระเบิด / แพ้ (Explosion sting)** | `Instrumental, massive sub-bass detonation impact, distorted metallic crash, shattered debris noise tail, sudden dead silence, 2 seconds, no vocals` |
| **ปลดระเบิดสำเร็จ / ชนะ** | `Instrumental, crisp mechanical lock-disarm click, short dark resolving minor chord on cold synth and low strings, restrained relief, 3 seconds, no vocals` |

---

**ทริคตอนใช้งาน**
- ตั้ง **Custom Mode → Instrumental** ด้วย เพื่อกันไม่ให้ AI แอบใส่เสียงร้อง
- ขอ **loop / no fade-out** เพราะเพลงต้องเปิดซ้ำขณะผู้เล่นหมุนกระบอกและเปิดช่อง
- ถ้าได้เพลงที่ tension ตึงเกินไปจนรบกวนสมาธิ ให้ลดคำว่า `distorted` และ `glitchy` ออก จะได้โทนที่อึดอัดแต่ยังโฟกัสกับการนับช่องได้ง่ายขึ้น

อยากให้ผมปรับโทนให้เป็น **cyberpunk อิเล็กทรอนิกส์ล้วน**, **ออร์เคสตร้าสไตล์ Christopher Nolan** หรือแต่งเป็น **เพลงสำหรับหน้าเมนู** เพิ่มอีกชุดไหมครับ?
