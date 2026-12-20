# Ex09 Event Registration Web Application
## Date:10/12/26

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
index.html

  <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><img class="sec-logo" src="img/sec-logo-01as-1.png" />
<div class="rectangle" ></div>
<div class="frame" ></div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="text-wrapper" >Username:</div>
<div class="ellipse" ></div>
<div class="text-wrapper-2" >Login</div>
<div class="text-wrapper-3" >Password:</div>
<div class="text-wrapper-4" >Sports Meet</div></div>
</body>
</html>

global.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold Italic", "weight": "600", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-SemiBold Italic";
  src: local("Inter-SemiBold Italic");
} 

.android-medium {
  background-color: #1cb4cc8f;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .sec-logo {
  position: absolute;
  top: 39px;
  left: 44px;
  width: 606px;
  height: 122px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.android-medium .rectangle {
  top: 299px;
  left: 100px;
  width: 500px;
  height: 461px;
  mix-blend-mode: overlay;
  position: absolute;
  background-color: #d9d9d9;
}

.android-medium .frame {
  position: absolute;
  top: 530px;
  left: 176px;
  width: 100px;
  height: 100px;
}

.android-medium .div {
  top: 542px;
  left: 168px;
  width: 344px;
  height: 66px;
  border-radius: 8px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-medium .rectangle-2 {
  top: 396px;
  left: 168px;
  width: 344px;
  height: 66px;
  border-radius: 8px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 408px;
  left: 176px;
  width: 167px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .ellipse {
  position: absolute;
  top: 647px;
  left: 226px;
  width: 233px;
  height: 80px;
  background-color: #0cf514;
  border-radius: 116.5px / 40px;
}

.android-medium .text-wrapper-2 {
  position: absolute;
  top: 660px;
  left: 294px;
  width: 126px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

style.css

.android-medium .text-wrapper-3 {
  position: absolute;
  top: 565px;
  left: 187px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-4 {
  position: absolute;
  top: 216px;
  left: 179px;
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

```

```
index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><img class="img" src="img/9c973fc03f0b6b86647f5a5669724494-1.png" />
<img class="rectangle" src="img/rectangle-2.svg" />
<div class="text-wrapper" >Name:</div>
<img class="rectangle-2" src="img/rectangle-3.svg" />
<div class="frame" ><img class="rectangle-3" src="img/rectangle-5.svg" />
<div class="div" >Gender:</div></div>
<img class="rectangle-4" src="img/rectangle-4.svg" />
<div class="text-wrapper-2" >Age:</div>
<div class="text-wrapper-3" >Dob:</div>
<img class="rectangle-5" src="img/rectangle-6.svg" />
<div class="text-wrapper-4" >Interested Games:</div></div>
</body>
</html>

global.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");

* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}

html,
body {
  margin: 0px;
  min-height: 100%;
}

/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}

a {
  text-decoration: none;
}

/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraLight Italic", "weight": "200", "style": "italic", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-ExtraLight Italic";
  src: local("Inter-ExtraLight Italic");
}

/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold", "weight": "800", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-ExtraBold";
  src: local("Inter-ExtraBold");
}

style.css

.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .img {
  position: absolute;
  top: 0;
  left: 0;
  width: 700px;
  height: 840px;
  aspect-ratio: 1.83;
}

.android-medium .rectangle {
  position: absolute;
  top: 43px;
  left: 50px;
  width: 572px;
  height: 85px;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 53px;
  left: 50px;
  width: 184px;
  font-family: "Inter-ExtraLight Italic", Helvetica;
  font-weight: 200;
  font-style: italic;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-2 {
  position: absolute;
  top: 230px;
  left: 37px;
  width: 248px;
  height: 86px;
}

.android-medium .frame {
  position: absolute;
  top: 374px;
  left: 61px;
  width: 549px;
  height: 115px;
}

.android-medium .rectangle-3 {
  position: absolute;
  top: 0;
  left: 0;
  width: 549px;
  height: 88px;
}

.android-medium .div {
  position: absolute;
  top: 18px;
  left: 14px;
  width: 279px;
  font-family: "Inter-ExtraLight Italic", Helvetica;
  font-weight: 200;
  font-style: italic;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-4 {
  position: absolute;
  top: 218px;
  left: 375px;
  width: 258px;
  height: 90px;
}

.android-medium .text-wrapper-2 {
  position: absolute;
  top: 230px;
  left: 61px;
  font-family: "Inter-ExtraLight Italic", Helvetica;
  font-weight: 200;
  font-style: italic;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-3 {
  position: absolute;
  top: 230px;
  left: 375px;
  width: 129px;
  font-family: "Inter-ExtraLight Italic", Helvetica;
  font-weight: 200;
  font-style: italic;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-5 {
  position: absolute;
  top: 614px;
  left: 149px;
  width: 452px;
  height: 184px;
}

.android-medium .text-wrapper-4 {
  position: absolute;
  top: 538px;
  left: 50px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

```
## OUTPUT:
Home page

![alt text](image.png)

main page

![alt text](image-1.png)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
