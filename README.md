<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Resume - Katesarapron</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Tahoma, sans-serif;
  background: #fff0f5;
  color: #59404b;
  line-height: 1.7;
}

.container {
  max-width: 900px;
  margin: 30px auto;
  background: white;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 5px 20px #d9aabb;
}

header {
  background: #f8dce8;
  text-align: center;
  padding: 35px;
}

header h1 {
  color: #9b5574;
}

.profile {
  width: 180px;
  height: 220px;
  object-fit: cover;
  border: 6px solid white;
  border-radius: 15px;
}

section {
  padding: 25px 35px;
}

h2 {
  color: #b45f87;
  border-bottom: 2px solid #f4c4d8;
  padding-bottom: 8px;
}

.gallery {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.gallery img {
  width: 100%;
  border-radius: 12px;
  border: 3px solid #f8dce8;
}

footer {
  background: #f8dce8;
  text-align: center;
  padding: 20px;
}

@media(max-width:600px) {
  .gallery {
    grid-template-columns: 1fr;
  }
}
</style>
</head>

<body>

<div class="container">

<header>
  <h1>My Resume</h1>
  <img src="cover.jpg" class="profile"
       alt="ภาพปกหน้า">

  <h2>เกศราพร ศรีหมาด</h2>
  <p>Katesarapron Seemart</p>
  <p>ชื่อเล่น : อารียา (Areeya)</p>
</header>

<section>
  <h2>ประวัติส่วนตัว</h2>
  <p>ชื่อ : เกศราพร ศรีหมาด</p>
  <p>ชื่อเล่น : อารียา</p>
  <p>วันเกิด : 4 มกราคม 2010</p>
  <p>อายุ : 15 ปี (ตามข้อมูลที่ให้ไว้)</p>
  <p>ที่อยู่ : จังหวัดกระบี่</p>
  <p>สถานศึกษา : วิทยาลัยเทคนิคกระบี่</p>
</section>

<section>
  <h2>ความสามารถและความสนใจ</h2>
  <p>• วิชาที่ชอบ : Graphic</p>
  <p>• กีฬาโปรด : Badminton</p>
  <p>• อาหารโปรด : Chocolate Bread</p>
  <p>• สีที่ชอบ : Purple, Black</p>
  <p>• งานอดิเรก : Play a game</p>
  <p>• สัตว์ที่ชอบ : Cat</p>
</section>

<section>
  <h2>ผลงานและประสบการณ์</h2>
  <p>
    ผ่านการฝึกอบรมหัวข้อ
    สร้างคลิปและโปสเตอร์ด้วย AI แบบมือโปร
  </p>
  <p>วันที่ 25 กรกฎาคม พ.ศ. 2569</p>
</section>

<section>
  <h2>ภาพผลงานของฉัน</h2>

  <div class="gallery">

    <div>
      <img src="certificate.jpg"
           alt="ใบประกาศนียบัตร">
      <p>ใบประกาศนียบัตรการอบรม</p>
    </div>

    <div>
      <img src="activity.jpg"
           alt="ภาพกิจกรรม">
      <p>ภาพขณะทำกิจกรรมฝึกปฏิบัติ</p>
    </div>

  </div>
</section>

<footer>
  <p>Thank you for visiting my resume 💗</p>
  <p>ขอบคุณที่เข้ามาอ่านประวัติของฉัน</p>
</footer>

</div>
</body>
</html>
