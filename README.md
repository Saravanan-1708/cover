# Ex.06 Book Front Cover Page Design
## Date:4/12/2026
## ref no:26008206

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
```

<!DOCTYPE html>
<html>
<head>
<title>MS Dhoni - Book Cover</title>
<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #111;
    font-family: Georgia, serif;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}

.cover {
    width: 400px;
    height: 570px;
    background: linear-gradient(#071b2e, #000);
    border: 4px solid #d4af37;
    text-align: center;
    color: white;
    padding: 25px;
    box-shadow: 0 0 25px #d4af37;
    position: relative;
    overflow: hidden;
}

.top {
    color: #d4af37;
    font-size: 16px;
    letter-spacing: 4px;
    margin-bottom: 15px;
}

h1 {
    font-size: 48px;
    color: #ffd700;
    letter-spacing: 3px;
}

.subtitle {
    font-size: 17px;
    margin: 10px;
    color: #eee;
}

.player {
    width: 100%;
    height: 290px;
    object-fit: cover;
    margin-top: 12px;
    border: 2px solid #d4af37;
}

.quote {
    font-size: 16px;
    font-style: italic;
    color: #ffd700;
    margin-top: 15px;
}

.author {
    position: absolute;
    bottom: 18px;
    left: 0;
    width: 100%;
    font-size: 15px;
    letter-spacing: 3px;
    color: white;
}
</style>
</head>

<body>

<div class="cover">

    <div class="top">THE LEGEND OF CRICKET</div>

    <h1>MS DHONI</h1>

    <div class="subtitle">
        THE UNTOLD STORY OF A LEGEND
    </div>

    <img class="player"
    src="https://images.unsplash.com/photo-1531415074968-036ba1b575da?w=800"
    alt="Cricket stadium">

    <div class="quote">
        "BELIEVE IN YOURSELF.<br>
        LEAD WITH COURAGE."
    </div>

    <div class="author">
        A JOURNEY OF LEADERSHIP & SUCCESS
    </div>

</div>

</body>
</html>

```


## OUTPUT:

![alt text](<Screenshot 2026-12-04 190954.png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
