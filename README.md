
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TOOTH CHECK | Dental Care</title>

<style>
:root {
    --bg: #f4faff;
    --card: #ffffff;
    --text: #243e53;
    --muted: #71869a;
    --primary: #258fc5;
    --primary-dark: #176c9b;
    --soft: #e4f4fc;
    --border: #dfedf5;
    --shadow: 0 8px 25px rgba(40,100,140,.08);
}

body.dark {
    --bg: #101e2c;
    --card: #1c3042;
    --text: #edf6fc;
    --muted: #b0c4d2;
    --primary: #64bce9;
    --primary-dark: #8bd0f2;
    --soft: #263f54;
    --border: #355065;
    --shadow: 0 8px 25px rgba(0,0,0,.2);
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background: var(--bg);
    color: var(--text);
    transition: .3s;
    line-height: 1.7;
}

button, input, textarea {
    font: inherit;
}

button {
    cursor: pointer;
}

header {
    background: var(--card);
    padding: 16px 6%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
    flex-wrap: wrap;
    box-shadow: var(--shadow);
    position: sticky;
    top: 0;
    z-index: 10;
}

.logo {
    font-size: 23px;
    font-weight: bold;
    color: var(--primary);
}

nav {
    display: flex;
    gap: 14px;
    flex-wrap: wrap;
    align-items: center;
}

nav a {
    color: var(--text);
    text-decoration: none;
    font-size: 13px;
}

nav a:hover {
    color: var(--primary);
}

.theme-btn {
    border: 1px solid var(--border);
    background: var(--soft);
    color: var(--text);
    padding: 7px 12px;
    border-radius: 20px;
}

.hero {
    padding: 80px 10%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 30px;
    background: linear-gradient(120deg, var(--soft), var(--bg));
}

.hero-content {
    max-width: 600px;
}

.tag {
    color: var(--primary);
    font-size: 12px;
    font-weight: bold;
    letter-spacing: 2px;
}

.hero h1 {
    font-size: clamp(34px, 5vw, 52px);
    line-height: 1.3;
    color: var(--primary-dark);
    margin: 15px 0;
}

.hero p {
    color: var(--muted);
    margin-bottom: 25px;
}

.hero-image {
    width: 230px;
    height: 230px;
    border-radius: 50%;
    background: var(--card);
    display: grid;
    place-items: center;
    font-size: 125px;
    box-shadow: var(--shadow);
    flex-shrink: 0;
}

.main-btn, .action-btn {
    background: var(--primary);
    color: white;
    padding: 11px 22px;
    border: none;
    border-radius: 25px;
    text-decoration: none;
    display: inline-block;
}

.main-btn:hover, .action-btn:hover {
    background: var(--primary-dark);
}

.action-btn:disabled {
    opacity: .5;
    cursor: not-allowed;
}

section {
    padding: 65px 8%;
    scroll-margin-top: 100px;
}

.section-title {
    text-align: center;
    margin-bottom: 12px;
    color: var(--primary-dark);
    font-size: 29px;
}

.section-desc {
    text-align: center;
    color: var(--muted);
    margin-bottom: 30px;
}

.grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 18px;
}

.card {
    background: var(--card);
    border: 1px solid var(--border);
    padding: 23px;
    border-radius: 18px;
    box-shadow: var(--shadow);
    transition: .2s;
}

.card:hover {
    transform: translateY(-4px);
}

.symptom-card {
    text-align: center;
    color: var(--text);
    width: 100%;
}

.symptom-card .emoji {
    font-size: 38px;
}

.symptom-card h3 {
    color: var(--primary);
    margin: 10px 0;
}

.symptom-card p {
    color: var(--muted);
    font-size: 13px;
}

.result {
    display: none;
    max-width: 800px;
    margin: 25px auto;
    padding: 25px;
    border-left: 5px solid var(--primary);
    background: var(--card);
    border-radius: 12px;
    box-shadow: var(--shadow);
}

.result h3 {
    color: var(--primary);
    margin-bottom: 12px;
}

.result p {
    margin: 7px 0;
}

.small-note {
    font-size: 13px;
    color: var(--muted);
    margin-top: 20px;
    text-align: center;
}

.knowledge {
    background: var(--soft);
}

.knowledge-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.knowledge-grid .card {
    text-align: center;
}

.knowledge-grid .emoji {
    font-size: 38px;
}

.knowledge-grid h3 {
    color: var(--primary);
    margin: 12px 0;
}

/* QUIZ */

.quiz-area {
    max-width: 750px;
    margin: auto;
    background: var(--card);
    padding: 30px;
    border-radius: 20px;
    box-shadow: var(--shadow);
}

.quiz-progress {
    color: var(--muted);
    margin-bottom: 15px;
}

.quiz-question {
    font-size: 21px;
    font-weight: bold;
    margin-bottom: 20px;
}

.quiz-option {
    display: block;
    width: 100%;
    padding: 13px;
    margin: 10px 0;
    border: 1px solid var(--border);
    border-radius: 12px;
    background: var(--bg);
    color: var(--text);
    text-align: left;
}

.quiz-option:hover {
    border-color: var(--primary);
    background: var(--soft);
}

.quiz-option:disabled {
    cursor: default;
    opacity: .85;
}

.quiz-feedback {
    margin: 15px 0;
    padding: 12px;
    background: var(--soft);
    border-radius: 10px;
}

.quiz-controls {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    margin-top: 20px;
}

/* CHECKLIST */

.checklist-area {
    max-width: 700px;
    margin: auto;
}

.check-item {
    display: flex;
    align-items: center;
    gap: 13px;
    background: var(--card);
    padding: 16px;
    margin: 12px 0;
    border-radius: 12px;
    border: 1px solid var(--border);
}

.check-item input {
    width: 20px;
    height: 20px;
    accent-color: var(--primary);
}

.progress-bg {
    background: var(--border);
    height: 12px;
    border-radius: 20px;
    overflow: hidden;
    margin: 15px 0;
}

.progress-fill {
    height: 100%;
    background: var(--primary);
    width: 0%;
    transition: .3s;
}

.progress-text {
    color: var(--primary);
    font-weight: bold;
}

/* APPOINTMENT */

.appointment-area {
    max-width: 650px;
    margin: auto;
    background: var(--card);
    padding: 28px;
    border-radius: 18px;
    box-shadow: var(--shadow);
}

.form-label {
    display: block;
    margin: 15px 0 5px;
    font-weight: bold;
}

.form-input {
    width: 100%;
    padding: 12px;
    border: 1px solid var(--border);
    border-radius: 10px;
    background: var(--bg);
    color: var(--text);
}

.appointment-list {
    margin-top: 25px;
}

.appointment-item {
    background: var(--soft);
    padding: 15px;
    border-radius: 12px;
    margin: 10px 0;
    display: flex;
    justify-content: space-between;
    gap: 10px;
    align-items: center;
    flex-wrap: wrap;
}

.delete-btn {
    background: #df6262;
    color: white;
    border: none;
    padding: 7px 12px;
    border-radius: 8px;
}

/* FAQ */

.faq-area {
    max-width: 800px;
    margin: auto;
}

.faq-item {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    margin: 12px 0;
    overflow: hidden;
}

.faq-question {
    width: 100%;
    padding: 17px;
    background: var(--card);
    color: var(--text);
    border: none;
    text-align: left;
    font-weight: bold;
    display: flex;
    justify-content: space-between;
    gap: 10px;
}

.faq-answer {
    display: none;
    padding: 0 17px 17px;
    color: var(--muted);
}

/* REVIEWS */

.review-area {
    max-width: 700px;
    margin: auto;
    background: var(--card);
    padding: 28px;
    border-radius: 20px;
    box-shadow: var(--shadow);
    border: 1px solid var(--border);
}

.review-area h3 {
    color: var(--primary-dark);
    margin-bottom: 12px;
}

.star-rating {
    display: flex;
    gap: 8px;
    margin: 15px 0;
}

.star-rating button {
    font-size: 38px;
    color: #cbd5df;
    background: none;
    border: none;
}

.star-rating button.active {
    color: #f3b52e;
}

#ratingText {
    color: var(--muted);
    margin-bottom: 20px;
}

#reviewForm label {
    display: block;
    margin: 14px 0 6px;
    font-weight: bold;
}

#reviewForm input,
#reviewForm textarea {
    width: 100%;
    padding: 12px;
    border: 1px solid var(--border);
    border-radius: 10px;
    background: var(--bg);
    color: var(--text);
}

#reviewForm textarea {
    min-height: 110px;
    resize: vertical;
}

#reviewForm button {
    margin-top: 15px;
}

.rating-summary {
    margin-top: 30px;
    padding: 22px;
    background: var(--soft);
    border-radius: 15px;
    text-align: center;
}

#averageRating {
    font-size: 35px;
    font-weight: bold;
    color: var(--primary);
}

#reviewCount {
    color: var(--muted);
}

.review-heading {
    margin-top: 30px;
}

.review-card {
    background: var(--bg);
    border: 1px solid var(--border);
    padding: 17px;
    border-radius: 12px;
    margin-top: 12px;
}

.review-card strong {
    color: var(--primary);
}

.review-stars {
    color: #e9ac36;
    margin: 5px 0;
}

.review-card p {
    overflow-wrap: anywhere;
}

.review-date {
    color: var(--muted);
    font-size: 12px;
    margin-top: 8px;
}

.contact {
    text-align: center;
    background: var(--soft);
}

.contact h2 {
    color: var(--primary-dark);
}

.contact p {
    margin: 10px 0;
}

footer {
    background: #176b99;
    color: white;
    padding: 22px;
    text-align: center;
    font-size: 13px;
}

@media(max-width: 850px) {
    .grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .knowledge-grid {
        grid-template-columns: 1fr;
    }
}

@media(max-width: 600px) {
    header {
        justify-content: center;
        text-align: center;
    }

    nav {
        justify-content: center;
        gap: 10px;
    }

    nav a {
        font-size: 12px;
    }

    .hero {
        flex-direction: column;
        text-align: center;
        padding: 55px 7%;
    }

    .hero-image {
        width: 165px;
        height: 165px;
        font-size: 90px;
    }

    .grid {
        grid-template-columns: 1fr 1fr;
        gap: 10px;
    }

    .card {
        padding: 16px 10px;
    }

    section {
        padding: 50px 6%;
    }

    .section-title {
        font-size: 25px;
    }

    .quiz-area, .appointment-area, .review-area {
        padding: 20px;
    }

    .star-rating button {
        font-size: 32px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">🦷 TOOTH CHECK</div>

    <nav>
        <a href="#home">หน้าแรก</a>
        <a href="#symptoms">ตรวจอาการ</a>
        <a href="#knowledge">ความรู้</a>
        <a href="#quiz">แบบทดสอบ</a>
        <a href="#checklist">เช็กลิสต์</a>
        <a href="#appointment">นัดหมาย</a>
        <a href="#faq">FAQ</a>
        <a href="#reviews">รีวิว</a>
        <button class="theme-btn" onclick="toggleTheme()" id="themeButton">🌙</button>
    </nav>
</header>

<!-- HOME -->

<section class="hero" id="home">
    <div class="hero-content">
        <p class="tag">YOUR DENTAL HEALTH MATTERS</p>

        <h1>รู้ทันอาการฟัน<br>ดูแลได้อย่างถูกวิธี</h1>

        <p>
            ยินดีต้อนรับสู่ TOOTH CHECK
            เว็บไซต์ให้ความรู้เกี่ยวกับสุขภาพฟัน
            ช่วยให้คุณเข้าใจอาการเบื้องต้น
            และเรียนรู้วิธีดูแลช่องปากอย่างเหมาะสม
        </p>

        <a href="#symptoms" class="main-btn">
            เริ่มต้นใช้งาน →
        </a>
    </div>

    <div class="hero-image">🦷</div>
</section>

<!-- SYMPTOMS -->

<section id="symptoms">
    <h2 class="section-title">ตรวจสอบอาการของคุณ</h2>

    <p class="section-desc">
        เลือกอาการที่กำลังพบเพื่อศึกษาสาเหตุที่เป็นไปได้
        และคำแนะนำเบื้องต้น
    </p>

    <div class="grid" id="symptomGrid"></div>

    <div class="result" id="symptomResult" aria-live="polite"></div>

    <p class="small-note">
        ข้อมูลนี้เป็นความรู้ทั่วไป ไม่ใช่การวินิจฉัยโรค
        หากมีอาการผิดปกติควรปรึกษาทันตแพทย์
    </p>
</section>

<!-- KNOWLEDGE -->

<section class="knowledge" id="knowledge">
    <h2 class="section-title">ความรู้เกี่ยวกับสุขภาพฟัน</h2>

    <p class="section-desc">
        เคล็ดลับง่าย ๆ เพื่อสุขภาพช่องปากที่ดี
    </p>

    <div class="knowledge-grid">

        <div class="card">
            <div class="emoji">🪥</div>
            <h3>แปรงฟันให้ถูกวิธี</h3>
            <p>
                แปรงฟันอย่างน้อยวันละ 2 ครั้ง
                ครั้งละประมาณ 2 นาที
                และใช้ยาสีฟันที่มีฟลูออไรด์
            </p>
        </div>

        <div class="card">
            <div class="emoji">🧵</div>
            <h3>ใช้ไหมขัดฟัน</h3>
            <p>
                ทำความสะอาดซอกฟันทุกวัน
                เพื่อช่วยกำจัดคราบอาหาร
                ในบริเวณที่แปรงสีฟันเข้าไม่ถึง
            </p>
        </div>

        <div class="card">
            <div class="emoji">🥛</div>
            <h3>เลือกรับประทานอาหาร</h3>
            <p>
                ลดการกินขนมและเครื่องดื่มที่มีน้ำตาลบ่อย ๆ
                และดื่มน้ำเปล่าเป็นประจำ
            </p>
        </div>

    </div>
</section>

<!-- QUIZ -->

<section id="quiz">
    <h2 class="section-title">แบบทดสอบความรู้สุขภาพฟัน</h2>

    <p class="section-desc">
        มาทดสอบความรู้เรื่องการดูแลช่องปากกัน!
    </p>

    <div class="quiz-area">
        <div id="quizContent"></div>
    </div>
</section>

<!-- CHECKLIST -->

<section id="checklist" class="knowledge">
    <h2 class="section-title">เช็กลิสต์ดูแลสุขภาพฟัน</h2>

    <p class="section-desc">
        กดเครื่องหมายเมื่อทำกิจกรรมเรียบร้อยแล้ว
    </p>

    <div class="checklist-area">
        <p class="progress-text" id="progressText">
            ทำสำเร็จ 0 จาก 4 รายการ
        </p>

        <div class="progress-bg">
            <div class="progress-fill" id="progressFill"></div>
        </div>

        <div id="checklistItems"></div>

        <button class="action-btn" onclick="resetChecklist()">
            เริ่มเช็กลิสต์ใหม่
        </button>
    </div>
</section>

<!-- APPOINTMENT -->

<section id="appointment">
    <h2 class="section-title">บันทึกวันนัดหมาย</h2>

    <p class="section-desc">
        บันทึกวันที่ต้องการไปตรวจสุขภาพฟัน
        เพื่อช่วยเตือนความจำ
    </p>

    <div class="appointment-area">

        <form id="appointmentForm">

            <label class="form-label" for="dentistName">
                ชื่อหรือสถานที่คลินิก
            </label>

            <input class="form-input" id="dentistName"
                type="text" maxlength="80"
                placeholder="เช่น คลินิกทันตกรรม" required>

            <label class="form-label" for="appointmentDate">
                วันที่นัดหมาย
            </label>

            <input class="form-input" id="appointmentDate"
                type="date" required>

            <label class="form-label" for="appointmentTime">
                เวลานัดหมาย
            </label>

            <input class="form-input" id="appointmentTime"
                type="time" required>

            <br><br>

            <button class="action-btn" type="submit">
                + บันทึกการนัดหมาย
            </button>

        </form>

        <div class="appointment-list">
            <h3>รายการนัดหมายของฉัน</h3>
            <div id="appointmentList"></div>
        </div>

        <p class="small-note">
            ระบบนี้ใช้บันทึกข้อมูลในเบราว์เซอร์เท่านั้น
            ไม่ได้ส่งข้อมูลไปยังคลินิก
        </p>
    </div>
</section>

<!-- FAQ -->

<section id="faq" class="knowledge">
    <h2 class="section-title">คำถามที่พบบ่อย</h2>

    <p class="section-desc">
        รวมคำถามเกี่ยวกับการดูแลสุขภาพฟัน
    </p>

    <div class="faq-area" id="faqArea"></div>
</section>

<!-- REVIEWS -->

<section id="reviews">
    <h2 class="section-title">ความคิดเห็นจากผู้ใช้งาน</h2>

    <p class="section-desc">
        ร่วมแบ่งปันความรู้สึกและให้คะแนนเว็บไซต์ TOOTH CHECK
    </p>

    <div class="review-area">

        <h3>คุณพึงพอใจกับเว็บไซต์มากแค่ไหน?</h3>

        <div class="star-rating" id="starRating">
            <button type="button" data-star="1" aria-label="1 ดาว">★</button>
            <button type="button" data-star="2" aria-label="2 ดาว">★</button>
            <button type="button" data-star="3" aria-label="3 ดาว">★</button>
            <button type="button" data-star="4" aria-label="4 ดาว">★</button>
            <button type="button" data-star="5" aria-label="5 ดาว">★</button>
        </div>

        <p id="ratingText">กรุณาเลือกคะแนน</p>

        <form id="reviewForm">

            <label for="reviewName">ชื่อผู้แสดงความคิดเห็น</label>

            <input id="reviewName" type="text"
                maxlength="40"
                placeholder="กรอกชื่อหรือชื่อเล่น"
                required>

            <label for="reviewMessage">ความคิดเห็น</label>

            <textarea id="reviewMessage"
                maxlength="500"
                placeholder="เขียนความคิดเห็นหรือข้อเสนอแนะ..."
                required></textarea>

            <button type="submit" class="action-btn">
                ส่งความคิดเห็น
            </button>

        </form>

        <div class="rating-summary">
            <h3>คะแนนเฉลี่ยเว็บไซต์</h3>
            <div id="averageRating">0.0 / 5</div>
            <p id="reviewCount">ยังไม่มีผู้ให้คะแนน</p>
        </div>

        <h3 class="review-heading">ความคิดเห็นทั้งหมด</h3>

        <div id="reviewList"></div>

        <p class="small-note">
            ความคิดเห็นจะถูกบันทึกไว้ในเบราว์เซอร์ของอุปกรณ์นี้
        </p>

    </div>
</section>

<!-- CONTACT -->

<section class="contact" id="contact">
    <h2>เริ่มต้นดูแลสุขภาพฟันตั้งแต่วันนี้</h2>

    <p>
        สุขภาพช่องปากที่ดีเริ่มต้นได้จากการดูแลตัวเองในทุกวัน
    </p>

    <p class="tag">YOUR SMILE, OUR CARE.</p>
</section>

<footer>
    <p>© 2026 TOOTH CHECK</p>
    <p>เว็บไซต์ให้ความรู้เกี่ยวกับสุขภาพฟัน</p>
</footer>

<script>

/* THEME */

function toggleTheme() {
    document.body.classList.toggle("dark");

    const isDark = document.body.classList.contains("dark");

    localStorage.setItem("toothTheme", isDark ? "dark" : "light");

    document.getElementById("themeButton").textContent =
        isDark ? "☀️" : "🌙";
}

if (localStorage.getItem("toothTheme") === "dark") {
    document.body.classList.add("dark");
    document.getElementById("themeButton").textContent = "☀️";
}


/* SYMPTOM CHECKER */

const symptoms = [
    {
        icon: "🤕",
        name: "ปวดฟัน",
        description: "มีอาการปวดหรือเจ็บบริเวณฟัน",
        cause: "อาจเกี่ยวข้องกับฟันผุ ฟันร้าว หรือการอักเสบของเนื้อเยื่อรอบฟัน",
        advice: "ควรเข้ารับการตรวจจากทันตแพทย์ โดยเฉพาะเมื่อปวดมาก ปวดต่อเนื่อง หรือมีอาการบวมร่วมด้วย"
    },
    {
        icon: "🥶",
        name: "เสียวฟัน",
        description: "เสียวฟันเมื่อรับประทานของร้อนหรือเย็น",
        cause: "อาจเกิดจากเคลือบฟันสึก เหงือกร่น หรือฟันผุ",
        advice: "ใช้แปรงขนนุ่มและยาสีฟันที่ช่วยลดอาการเสียวฟัน หากอาการเกิดบ่อยควรพบทันตแพทย์"
    },
    {
        icon: "🩷",
        name: "เหงือกบวม",
        description: "เหงือกบวมหรือมีอาการอักเสบ",
        cause: "อาจเกี่ยวข้องกับคราบแบคทีเรียหรือการอักเสบของเหงือก",
        advice: "ทำความสะอาดช่องปากอย่างอ่อนโยน หากมีหนอง ไข้ หรือบวมมากควรรีบพบทันตแพทย์"
    },
    {
        icon: "🩸",
        name: "เลือดออกตามไรฟัน",
        description: "มีเลือดออกขณะแปรงฟัน",
        cause: "อาจเกิดจากเหงือกอักเสบหรือการแปรงฟันแรงเกินไป",
        advice: "ใช้แปรงขนนุ่มและทำความสะอาดซอกฟัน หากเลือดออกซ้ำ ๆ ควรตรวจสุขภาพเหงือก"
    },
    {
        icon: "🦷",
        name: "ฟันผุ",
        description: "มีจุดดำ รู หรือรอยบนฟัน",
        cause: "อาจเกิดจากแบคทีเรียในช่องปากที่เปลี่ยนน้ำตาลเป็นกรด ทำให้ฟันสูญเสียแร่ธาตุ",
        advice: "ควรพบทันตแพทย์เพื่อตรวจและรักษา ไม่ควรพยายามแก้ไขฟันผุด้วยตัวเอง"
    },
    {
        icon: "😮",
        name: "กลิ่นปาก",
        description: "รู้สึกว่ามีกลิ่นไม่พึงประสงค์ในช่องปาก",
        cause: "อาจเกี่ยวข้องกับคราบแบคทีเรีย เศษอาหารบนลิ้น ฟันผุ หรือปากแห้ง",
        advice: "แปรงฟัน ทำความสะอาดลิ้น ใช้ไหมขัดฟัน และดื่มน้ำให้เพียงพอ หากยังเป็นต่อเนื่องควรปรึกษาทันตแพทย์"
    },
    {
        icon: "👄",
        name: "แผลในปาก",
        description: "มีแผลหรือจุด
