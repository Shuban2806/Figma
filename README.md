# Ex08 Event Registration Web Application
## Date:
6/12/2026
## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>CSK Poster</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    display: flex;
    gap: 14px;
    background: #f5f5f5;
    font-family: Arial, sans-serif;
  }

  img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  .col { height: 505px; display: flex; flex-direction: column; }
  .col1 { width: 331px; }
  .col2 { width: 327px; }
  .col3 { width: 250px; }

  /* ---------- Column 1 ---------- */
  .green {
    height: 312px;
    background: linear-gradient(135deg, #3fbf2a, #5fe03a, #2fa51f);
  }

  .blue { flex: 1; background: #3322e0; position: relative; }

  .sports {
    position: absolute; left: 24px; top: 53px;
    width: 130px; height: 58px;
    background: #00f02a;
    font-size: 22px; font-weight: bold;
    display: flex; align-items: center; justify-content: center;
  }

  .circle {
    position: absolute; left: 187px; top: 31px;
    width: 107px; height: 107px;
    border-radius: 50%;
    background: #ff14e8;
    font-size: 24px; font-weight: bold;
    display: flex; align-items: center; justify-content: center;
  }

  .bar {
    position: absolute; left: 24px; bottom: 8px;
    width: 284px; height: 18px;
    background: #000;
  }

  /* ---------- Column 2 ---------- */
  .black { height: 180px; background: #000; }

  .mint { flex: 1; background: #26f0b0; position: relative; }

  .red {
    position: absolute; left: 40px; top: 190px;
    width: 233px; height: 52px;
    background: #e80000;
    padding: 10px;
    font-size: 12px; font-weight: bold;
  }

  /* ---------- Column 3 ---------- */
  .photo { height: 326px; }

  .cyan { flex: 1; background: #8cf8e8; padding: 18px 12px; }

  .lime {
    height: 100%;
    background: #6ee82c;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    gap: 30px;
  }
  .lime h1 { font-size: 34px; font-style: italic; font-weight: 900; }
  .lime p  { font-size: 10px; font-weight: bold; }
</style>
</head>

<body>

  <!-- Column 1 -->
  <div class="col col1">
    <div class="green"><img src="csk.png" alt="CSK"></div>
    <div class="blue">
      <div class="sports">SPORTS...</div>
      <div class="circle">CSK</div>
      <div class="bar"></div>
    </div>
  </div>

  <!-- Column 2 -->
  <div class="col col2">
    <div class="black"><img src="tamil.png" alt="Tamil"></div>
    <div class="mint">
      <div class="red">I am Shuban from Saveetha Engineering College</div>
    </div>
  </div>

  <!-- Column 3 -->
  <div class="col col3">
    <div class="photo"><img src="surya.png" alt="Suryakumar Yadav"></div>
    <div class="cyan">
      <div class="lime">
        <h1>CRICKET</h1>
        <p>SURYAKUMAR YADAV</p>
      </div>
    </div>
  </div>

</body>
</html>

```

## OUTPUT:

 <img width="1192" height="662" alt="Screenshot 2026-12-06 130155" src="https://github.com/user-attachments/assets/50b93f37-1c00-4dbd-8d4f-e78600e788df" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
