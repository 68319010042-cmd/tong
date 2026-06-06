<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>เว็บไซต์แนะนำตัวเอง</title>

  <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;700&display=swap" rel="stylesheet">

  <style>
    *{
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    /* เพิ่ม smooth scroll เวลาคลิกเมนู */
    html {
      scroll-behavior: smooth;
    }

    body{
      font-family: 'Kanit', sans-serif;
      background: #f4f6f9;
      color: #333;
      line-height: 1.6;
    }

    /* ===== Header ===== */
    header{
      background: linear-gradient(135deg, #d90429, #ef233c);
      color: white;
      text-align: center;
      padding: 60px 20px;
      box-shadow: 0 6px 15px rgba(0,0,0,0.2);
    }

    header h1{
      font-size: 48px;
      margin-bottom: 15px;
      letter-spacing: 2px;
      text-shadow: 2px 2px 5px rgba(0,0,0,0.3);
    }

    header p{
      font-size: 20px;
      opacity: 0.9;
    }

    /* ===== Navigation ===== */
    nav{
      background: #2b2d42;
      padding: 15px;
      position: sticky;
      top: 0;
      z-index: 1000;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    }

    nav ul{
      list-style: none;
      display: flex;
      justify-content: center;
      gap: 30px;
    }

    nav a{
      color: white;
      text-decoration: none;
      font-size: 18px;
      font-weight: 500;
      transition: all 0.3s ease;
    }

    nav a:hover{
      color: #ffd60a;
      transform: scale(1.1);
    }

    /* ===== Section ===== */
    .container{
      width: 90%;
      max-width: 1100px;
      margin: 40px auto;
    }

    section{
      background: white;
      margin-bottom: 30px;
      padding: 40px;
      border-radius: 20px;
      box-shadow: 0 6px 15px rgba(0,0,0,0.1);
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }

    section:hover{
      transform: translateY(-5px);
      box-shadow: 0 8px 20px rgba(0,0,0,0.15);
    }

    section h2{
      color: #d90429;
      margin-bottom: 20px;
      font-size: 26px;
      border-left: 5px solid #ef233c;
      padding-left: 10px;
    }

    /* ===== Profile ===== */
    .profile{
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 25px;
    }

    .profile img{
      width: 220px;
      border-radius: 15px;
      border: 5px solid #ef233c;
      transition: transform 0.3s ease;
    }

    .profile img:hover{
      transform: scale(1.05);
    }

    /* ===== Education & Experience Timeline ===== */
    .timeline-item {
      position: relative;
      padding-left: 25px;
      margin-bottom: 20px;
      border-left: 2px solid #ef233c;
    }

    .timeline-item::before {
      content: "";
      position: absolute;
      left: -7px;
      top: 8px;
      width: 12px;
      height: 12px;
      background-color: #ffd60a;
      border: 2px solid #ef233c;
      border-radius: 50%;
    }

    .timeline-year {
      font-weight: bold;
      color: #d90429;
      font-size: 16px;
    }

    .timeline-title {
      font-size: 18px;
      font-weight: 500;
      color: #2b2d42;
    }

    .timeline-detail {
      font-size: 16px;
      color: #555;
    }

    /* ===== Skills ===== */
    .skills ul{
      margin-left: 20px;
      list-style: square;
      color: #444;
    }

    .skills li{
      margin-bottom: 10px;
      font-size: 18px;
    }

    /* ===== Contact ===== */
    #contact p{
      font-size: 18px;
      margin-bottom: 10px;
    }

    #contact p::before{
      content: "📌 ";
      color: #ef233c;
    }

    /* ===== Footer ===== */
    footer{
      background: #2b2d42;
      color: white;
      text-align: center;
      padding: 25px;
      margin-top: 40px;
      font-size: 16px;
      letter-spacing: 1px;
    }

    /* ===== Responsive ===== */
    @media(max-width:768px){
      .profile{
        flex-direction: column;
        text-align: center;
      }

      nav ul{
        flex-direction: column;
        align-items: center;
        gap: 15px;
      }

      header h1{
        font-size: 32px;
      }
    }
  </style>
</head>

<body id="top">

  <header>
    <h1>เว็บไซต์แนะนำตัวเองของนายบุญญฤทธิ์</h1>
    <p>ยินดีต้อนรับสู่เว็บไซต์ส่วนตัวของนายบุญญฤทธิ์</p>
  </header>

  <nav>
    <ul>
      <li><a href="#top">หน้าแรก</a></li>
      <li><a href="#education">ประวัติการศึกษา</a></li>
      <li><a href="#experience">ประสบการณ์</a></li>
      <li><a href="#skills">ทักษะ</a></li>
      <li><a href="#contact">ติดต่อ</a></li>
    </ul>
  </nav>

  <div class="container">

    <section id="about">
      <h2>เกี่ยวกับฉัน</h2>
      <div class="profile">
        <img src="D:\งานวิชาFont-End/tong.jpg" alt="profile">
        <div>
          <h3>นายบุญญฤทธิ์ ช่างสงวน(ต้อง)</h3>
          <p>
            เป็นนักศึษา
            แผนกวิชาเทคโนโลยีสารสนเทศ
            วิทยาลัยเทคนิคสว่างแดนดิน
          </p>
        </div>
      </div>
    </section>

    <section id="education">
      <h2>ประวัติการศึกษา</h2>
      
      <div class="timeline-item">
        <div class="timeline-year">ปัจจุบันกำลังศึกษา</div>
        <div class="timeline-title">ระดับประกาศนียบัตรวิชาชีพชั้นสูง (ปวส.)</div>
        <div class="timeline-detail">สาขาวิชาเทคโนโลยีสารสนเทศ | วิทยาลัยเทคนิคสว่างแดนดิน</div>
      </div>

      <div class="timeline-item">
        <div class="timeline-year">พ.ศ. 2567 สำเร็จการศึกษา</div>
        <div class="timeline-title">ระดับประกาศนียบัตรวิชาชีพ (ปวช.)</div>
        <div class="timeline-detail">สาขาวิชาเทคโนโลยีสารสนเทศ | วิทยาลัยเทคนิคสว่างแดนดิน</div>
      </div>
    </section>

    <section id="experience">
      <h2>ประสบการณ์ทำงาน / ผลงาน</h2>

      <div class="timeline-item">
        <div class="timeline-year">ฝึกงาน (Internship)</div>
        <div class="timeline-title">ที่บริษัท ฟู้ดแพชชั้น จำกัด</div>
        <div class="timeline-detail">ร้าน บาร์บีคิวพลาซ่า</div>
      </div>

      <div class="timeline-item">
        <div class="timeline-year">ฝึกงาน (Internship)</div>
        <div class="timeline-title">ที่บริษัท ฟูจิคูระ อิเล็กทรอนิกส์</div>
        <div class="timeline-detail">ตำแหน่งพนักงานฝ่ายผลิต</div>
      </div>
    </section>

    <section id="skills" class="skills">
      <h2>ทักษะความสามารถ</h2>
      <ul>
        <li>HTML / CSS / JavaScript ได้นิดหน่อย</li>
        <li>เล่นดนตรีได้นิดหน่อย</li>
        <li>เล่นกีฬาได้นิดหน่อย</li>
      </ul>
    </section>

    <section id="contact">
      <h2>ช่องทางติดต่อ</h2>
      <p>Email : 65209010078@swdtcmail.com</p>
      <p>โทรศัพท์ : 098-765-4321</p>
    </section>

  </div>

  <footer>
    <p>เว็บไซต์แนะนำตัวเองของนายบุญญฤทธิ์</p>
  </footer>

</body>
</html>
